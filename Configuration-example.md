## This wiki shows one of the possible configuration files to be used with WMArchive service

```
"""
WMArchive configuration file.
"""

import socket
from WMCore.Configuration import Configuration
from os import path

HOST = socket.gethostname().lower()
ROOTDIR = '/data/wma' # replace this with some placeholder for cmsweb deployment
config = Configuration()

main = config.section_("main")
srv = main.section_("server")
srv.thread_pool = 30
main.application = "wmarchive"
main.port = 8247  # main application port it listens on
main.index = 'data' # Configuration requires index attribute

# Security configuration, should be defined separately
#main.authz_defaults = {"role": None, "group": None, "site": None}
#sec = main.section_("tools").section_("cms_auth")
#sec.key_file = "%s/auth/wmcore-auth/header-auth-key" % ROOTDIR

# this is where the application will be mounted, where the REST API
# is reachable and this features in CMS web frontend rewrite rules
app = config.section_(main.application)
app.admin = "cms-service-webtools@cern.ch"
app.description = "CMS data operations WMArchive."
app.title = "CMS Request Manager (WMArchive)"

# define different views for our application
views = config.section_("views")
# web UI interface
ui = views.section_('ui')
ui.object = 'WMArchive.Service.FrontPage.FrontPage'

# REST interface
data = views.section_('data')
data.object = 'WMArchive.Service.RestApi.RestInterface'
#data.short_storage_uri = 'fileio:%s/data/storage' % ROOTDIR
#data.short_storage_uri = 'avroio:%s/data/storage/schema.avsc' % ROOTDIR
data.short_storage_uri = 'mongodb://localhost:8230'
data.long_storage_uri = 'hadoop'
```