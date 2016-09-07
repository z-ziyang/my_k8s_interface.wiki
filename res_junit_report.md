#!/usr/bin/env python
# -*- coding: UTF-8 -*-
"""
根據結果產生 測試報告
"""
from xml_factory import TestCase, TestSuite


def generate_rs_reporter(gp_case_suites = None):
    if gp_case_suites is None:
        pass

    test_cases = []
    test_suites = []
    if len(gp_case_suites['gr']) > 0:
        for r in gp_case_suites['gr']:
            case = None
            if r.passed:
                case = TestCase(classname=r.test.group, name=r.test.name, case_run_time=r.speedtime)
                test_cases.append(case)
            else:
                for failure in r.failures:
                    case = None
                    case = TestCase(classname=r.test.group, name=r.test.name, case_run_time=r.speedtime)
                    case.add_failure_info(message=failure.failure_type, output=failure.message)
                    test_cases.append(case)
        suite = TestSuite(name=gp_case_suites['group'], timestamp=gp_case_suites['testenddate'],
                              hostname=gp_case_suites['hostname'], test_cases=test_cases)
        test_suites.append(suite)
    file_report = open("history/test-{}.xml".format(gp_case_suites['group'].lower().replace(" ", "-")), "w+")
    TestSuite.to_file(file_descriptor=file_report, test_suites=test_suites, encoding='utf-8')