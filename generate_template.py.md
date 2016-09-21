# -*- coding: utf-8 -*-
import os, sys



if __name__=='__main__':
    for arg in sys.argv:
        if '--url' in arg:
            url = str(arg.split('=')[1])

    if len(url) == 0:
        print 'the request url is not none!'
        sys.exit()
    os.system('java -jar testTemplate-generator.jar {0}'.format(url))



