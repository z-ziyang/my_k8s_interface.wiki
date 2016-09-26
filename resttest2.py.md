def write_benchmark_json(file_out, benchmark_result, benchmark, test_config=TestConfig()):
    """ Writes benchmark to file as json """
    json.dump(benchmark_result, file_out, default=safe_to_json)


def write_benchmark_csv(file_out, benchmark_result, benchmark, test_config=TestConfig()):
    """ Writes benchmark to file as csv """
    writer = csv.writer(file_out)
    writer.writerow(('Benchmark', benchmark_result.name))
    writer.writerow(('Benchmark Group', benchmark_result.group))
    writer.writerow(('Failures', benchmark_result.failures))

    # Write result arrays
    if benchmark_result.results:
        writer.writerow(('Results', ''))
        writer.writerows(metrics_to_tuples(benchmark_result.results))
    if benchmark_result.aggregates:
        writer.writerow(('Aggregates', ''))
        writer.writerows(benchmark_result.aggregates)


# Method to call when writing benchmark file
OUTPUT_METHODS = {u'csv': write_benchmark_csv, u'json': write_benchmark_json}


def log_failure(failure, context=None, test_config=TestConfig()):
    """ Log a failure from a test """
    logger.error("Failure type :  {0} ".format(failure.failure_type))
    logger.error("Failure message :  {0} ".format(failure.message))
    if failure.details:
        logger.error("Failure details :  {0}".format(str(failure.details)))


def run_testsets(testsets):
    """ Execute a set of tests, using given TestSet list input """

    group_failure_counts = dict()
    total_failures = 0
    myinteractive = False
    curl_handle = pycurl.Curl()
    myconfig = None
    group_results = dict()
    total_success_count = 0
    total_count = 0
    group_total_count = dict()
    every_total_count = dict()

    for testset in testsets:
        mytests = testset.tests
        myconfig = testset.config
        mybenchmarks = testset.benchmarks
        context = Context()

        # Bind variables & add generators if pertinent
        if myconfig.variable_binds:
            context.bind_variables(myconfig.variable_binds)
        if myconfig.generators:
            for key, value in myconfig.generators.items():
                context.add_generator(key, value)

        # Make sure we actually have tests to execute
        if not mytests and not mybenchmarks:
            # no tests in this test set, probably just imports.. skip to next
            # test set
            break

        myinteractive = True if myinteractive or myconfig.interactive else False

        # Run tests, collecting statistics as needed

        for i in range(0, myconfig.count):
            group_results = dict()
            for test in mytests:
                # Initialize the dictionaries to store test fail counts and results
                if test.group not in group_total_count.keys():
                    group_total_count[test.group] = dict()
                    every_total_count[test.group] = dict()
                if test.name not in group_total_count[test.group].keys():
                    group_total_count[test.group][test.name] = 0
                    every_total_count[test.group][test.name] = 0

                if test.group not in group_results:
                    group_results[test.group] = list()
                    group_failure_counts[test.group] = 0


                logger.info('Group : {0}'.format(test.group))
                logger.info('Test Name : {0}'.format(test.name))
                # handle test.name encoding
                #if(isinstance(test.name, unicode)):
                #    test.name = test.name.encode('utf-8')

                # Add constraint check @jayce
                tolerate_times = 1
                if test.tolerate is not None:
                    tolerate_times = test.tolerate
                for ii in range(tolerate_times):

                    result = run_test(test, test_config=myconfig, context=context, curl_handle=curl_handle)
                    time.sleep(1)
                    if ii != 0:
                        # print("The (%d) Attempt..." % (ii))
                        logger.warning('The  : {0} Attempt..'.format(int(ii)))
                    if result.passed:
                        break

                # test add time
                result.body = None  # Remove the body, save some memory!
                every_total_count[test.group][test.name] += 1
                total_count += 1
                if not result.passed:  # Print failure, increase failure counts for that test group
                    # Use result test URL to allow for templating
                    logger.error('Test Result : {0}'.format('Failed'))
                    logger.error('HTTP Status Code : {0}'.format(str(result.response_code)))
                    # Print test failure reasons
                    if result.failures:
                        for failure in result.failures:
                            log_failure(failure, context=context,
                                        test_config=myconfig)

                    # Increment test failure counts for that group (adding an entry
                    # if not present)
                    failures = group_failure_counts[test.group]
                    failures = failures + 1
                    group_failure_counts[test.group] = failures

                else:  # Test passed, print results
                    group_total_count[test.group][test.name] += 1
                    total_success_count += 1
                    logger.info('Test Result : {0}'.format('Succeeded'))

                logger.info('{0} test end\n\n'.format(test.name))
                # for i in range(len(group_results[test.group])):
                #     print group_results[test.group][i].test.name

                # Add results for this test group to the resultset

                group_results[test.group].append(result)


                # handle stop_on_failure flag
                if not result.passed and test.stop_on_failure is not None and test.stop_on_failure:
                    print(
                        'STOP ON FAILURE! stopping test set execution, continuing with other test sets')
                    break

            # for i in group_results[test.group]:
            #     print i.test.name
            for benchmark in mybenchmarks:  # Run benchmarks, analyze, write
                if not benchmark.metrics:
                    logger.debug('Skipping benchmark, no metrics to collect')
                    continue

                logger.info("Benchmark Starting: " + benchmark.name +
                            " Group: " + benchmark.group)
                benchmark_result = run_benchmark(
                    benchmark, myconfig, context=context)
                print(benchmark_result)
                logger.info("Benchmark Done: " + benchmark.name +
                            " Group: " + benchmark.group)

                if benchmark.output_file:  # Write file
                    logger.debug(
                        'Writing benchmark to file in format: ' + benchmark.output_format)
                    write_method = OUTPUT_METHODS[benchmark.output_format]
                    my_file = open(benchmark.output_file, 'w')  # Overwrites file
                    logger.debug("Benchmark writing to file: " +
                                 benchmark.output_file)
                    write_method(my_file, benchmark_result,
                                 benchmark, test_config=myconfig)
                    my_file.close()
              #########################
            # test_count = len(group_results[test.group])
            failures = group_failure_counts[test.group]
            total_failures = total_failures + failures

            # passfail = {True: u'SUCCEEDED: ', False: u'FAILED: '}
            # output_string = "Test Group {0} {1}: {2}/{3} Tests Passed !".format(test.group, passfail[failures == 0],
            #                                                                    str(test_count - failures),
            #                                                                    str(test_count))
                ########################
            # if myconfig.skip_term_colors:
            #     print(output_string)
            # else:
            #     if failures > 0:
            #         logger.info('\033[91m' + output_string + '\033[0m')
            #     else:
            #         logger.info('\033[92m' + output_string + '\033[0m')
            logger.info('############################\n')
    if myinteractive:
        # a break for when interactive bits are complete, before summary data
        print("===================================")

    # Print summary results
    testenddate = datetime.datetime.now().isoformat()
    for group in sorted(group_results.keys()):

        if group in group_total_count.keys():
            for r in group_results[group]:
                if r.test.name in group_total_count[group].keys():
                    r.test.name = "{0} ({1}/{2})".format(r.test.name,
                                                       group_total_count[group][r.test.name],
                                                         every_total_count[group][r.test.name])

        output = "The Group {0} Total : {1}/{2} Passed!".format(group, str(total_success_count),
                                                     str(total_count))
        if total_success_count < total_count:
            print('\033[91m' + output + '\033[0m')
        else:
            print('\033[92m' + output + '\033[0m')


        if myconfig.junit:
            gp_case_suites = {
                "failures": failures,
                "group": group,
                "testenddate": testenddate,
                "hostname": os.uname()[1],
                "gr": group_results[group]
            }
            result_junit_reporter.generate_rs_reporter(gp_case_suites)

    return total_failures


def register_extensions(modules):
    """ Import the modules and register their respective extensions """
    if isinstance(modules, basestring):  # Catch supplying just a string arg
        modules = [modules]
    for ext in modules:
        # Get the package prefix and final module name
        segments = ext.split('.')
        module = segments.pop()
        package = '.'.join(segments)
        # Necessary to get the root module back
        module = __import__(ext, globals(), locals(), package)

        # Extensions are registered by applying a register function to sets of
        # registry name/function pairs inside an object
        extension_applies = {
            'VALIDATORS': validators.register_validator,
            'COMPARATORS': validators.register_comparator,
            'VALIDATOR_TESTS': validators.register_test,
            'EXTRACTORS': validators.register_extractor,
            'GENERATORS': generators.register_generator
        }

        has_registry = False
        for registry_name, register_function in extension_applies.items():
            if hasattr(module, registry_name):
                registry = getattr(module, registry_name)
                for key, val in registry.items():
                    register_function(key, val)
                if registry:
                    has_registry = True

        if not has_registry:
            raise ImportError(
                "Extension to register did not contain any registries: {0}".format(ext))


# AUTOIMPORTS, these should run just before the main method, to ensure
# everything else is loaded
try:
    import jsonschema

    register_extensions('pyresttest.ext.validator_jsonschema')
except ImportError as ie:
    logging.debug(
        "Failed to load jsonschema validator, make sure the jsonschema module is installed if you wish to use schema validators.")

try:
    import jmespath

    register_extensions('pyresttest.ext.extractor_jmespath')
except ImportError as ie:
    logging.debug(
        "Failed to load jmespath extractor, make sure the jmespath module is installed if you wish to use jmespath extractor.")


def main(args):
    """
    Execute a test against the given base url.
    Keys allowed for args:
        url           - REQUIRED - Base URL
        test          - REQUIRED - Test file (yaml)
        print_bodies  - OPTIONAL - print response body
        print_headers  - OPTIONAL - print response headers
        log           - OPTIONAL - set logging level {debug,info,warning,error,critical} (default=warning)
        interactive   - OPTIONAL - mode that prints info before and after test exectuion and pauses for user input for each test
        absolute_urls - OPTIONAL - mode that treats URLs in tests as absolute/full URLs instead of relative URLs
        skip_term_colors - OPTIONAL - mode that turn off the output term colors
        noproxy       - OPTIONAL - mode that behaves like curl --noproxy
    """

    if 'log' in args and args['log'] is not None:
        logger.setLevel(LOGGING_LEVELS.get(
            args['log'].lower(), logging.NOTSET))

    if 'import_extensions' in args and args['import_extensions']:
        extensions = args['import_extensions'].split(';')
        # We need to add current folder to working path to import modules
        working_folder = args['cwd']
        if working_folder not in sys.path:
            sys.path.insert(0, working_folder)
        register_extensions(extensions)

    test_file = args['test']
    test_structure = read_test_file(test_file)

    my_vars = None
    if 'vars' in args and args['vars'] is not None:
        my_vars = yaml.safe_load(args['vars'])
    if my_vars and not isinstance(my_vars, dict):
        raise Exception("Variables must be a dictionary!")

    # Set up base URL
    base_url = args['url']

    if 'absolute_urls' in args and args['absolute_urls']:
        base_url = ''

    tests = parse_testsets(base_url, test_structure,
                           working_directory=os.path.dirname(test_file), vars=my_vars)

    # Override configs from command line if config set
    for t in tests:
        if 'print_bodies' in args and args['print_bodies'] is not None and bool(args['print_bodies']):
            t.config.print_bodies = safe_to_bool(args['print_bodies'])

        if 'print_headers' in args and args['print_headers'] is not None and bool(args['print_headers']):
            t.config.print_headers = safe_to_bool(args['print_headers'])

        if 'interactive' in args and args['interactive'] is not None:
            t.config.interactive = safe_to_bool(args['interactive'])

        if 'verbose' in args and args['verbose'] is not None:
            t.config.verbose = safe_to_bool(args['verbose'])

        if 'ssl_insecure' in args and args['ssl_insecure'] is not None:
            t.config.ssl_insecure = safe_to_bool(args['ssl_insecure'])

        if 'skip_term_colors' in args and args['skip_term_colors'] is not None:
            t.config.skip_term_colors = safe_to_bool(args['skip_term_colors'])

        if 'noproxy' in args and args['noproxy'] is not None:
            t.config.noproxy = args['noproxy']

        if 'junit' in args and args['junit'] is not None:
            t.config.junit = safe_to_bool(args['junit'])

        if 'count' in args and args['count'] is not None:
            try:
                t.config.count = int(args['count'])
            except Exception as e:
                logger.error("the count must be number")
                sys.exit(0)



    # Execute all testsets
    failures = run_testsets(tests)

    sys.exit(0)


def parse_command_line_args(args_in):
    """ Runs everything needed to execute from the command line, so main method is callable without arg parsing """
    parser = OptionParser(
        usage="usage: %prog base_url test_filename.yaml [options] ")
    parser.add_option(u"--print-bodies", help="Print all response bodies",
                      action="store", type="string", dest="print_bodies")
    parser.add_option(u"--print-headers", help="Print all response headers",
                      action="store", type="string", dest="print_headers")
    parser.add_option(u"--log", help="Logging level",
                      action="store", type="string")
    parser.add_option(u"--interactive", help="Interactive mode",
                      action="store", type="string")
    parser.add_option(
        u"--url", help="Base URL to run tests against", action="store", type="string")
    parser.add_option(u"--test", help="Test file to use",
                      action="store", type="string")
    parser.add_option(u'--import_extensions',
                      help='Extensions to import, separated by semicolons', action="store", type="string")
    parser.add_option(
        u'--vars', help='Variables to set, as a YAML dictionary', action="store", type="string")
    parser.add_option(u'--verbose', help='Put cURL into verbose mode for extra debugging power',
                      action='store_true', default=False, dest="verbose")
    parser.add_option(u'--ssl-insecure', help='Disable cURL host and peer cert verification',
                      action='store_true', default=False, dest="ssl_insecure")
    parser.add_option(u'--absolute-urls', help='Enable absolute URLs in tests instead of relative paths',
                      action="store_true", dest="absolute_urls")
    parser.add_option(u'--skip_term_colors', help='Turn off the output term colors',
                      action='store_true', default=False, dest="skip_term_colors")
    parser.add_option(u'--noproxy', help='Comma-separated list of hosts which do not use a proxy',
                      action="store", type="string")
    parser.add_option(u'--junit', help='Output JUnit XML for each test group',
                      action='store_true', default=False, dest="junit")
    parser.add_option(u'--count', help='The junit test counts',
                      action='store', type="string")

    (args, unparsed_args) = parser.parse_args(args_in)
    args = vars(args)

    # Handle url/test as named, or, failing that, positional arguments
    if not args['url'] or not args['test']:
        if len(unparsed_args) == 2:
            args[u'url'] = unparsed_args[0]
            args[u'test'] = unparsed_args[1]
        elif len(unparsed_args) == 1 and args['url']:
            args['test'] = unparsed_args[0]
        elif len(unparsed_args) == 1 and args['test']:
            args['url'] = unparsed_args[0]
        else:
            parser.print_help()
            parser.error(
                "wrong number of arguments, need both url and test filename, either as 1st and 2nd parameters or via --url and --test")

    # So modules can be loaded from current folder
    args['cwd'] = os.path.realpath(os.path.abspath(os.getcwd()))
    return args


def command_line_run(args_in):
    args = parse_command_line_args(args_in)
    main(args)


# Allow import into another module without executing the main method
if (__name__ == '__main__'):

    command_line_run(sys.argv[1:])
