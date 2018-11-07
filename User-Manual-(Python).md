# Introduction

The purpose of this page is to describe the commands available provided by the CDP4-Scripts library in a Python 3.x environment.

# Importing the library and Initialization

    import sys
    import clr

    sys.path.append('/path/to/cdp4ScriptLib/') # add the path to where the CDP4-Scripts library is installed
    clr.AddReference('CDP4Scripts') # Loads the CDP4Scripts dll with pythonnet

    from CDP4Scripts import Cdp4Service 
    service = Cdp4Service('<username>', '<password>', '<server-url>', '<proxy-user>', '<proxy-password>', '<proxy-url>', 
    '<Service-Type>')
        # username: account userame (mandatory)
        # password: account password (mandatory)
        # server-url: web-service url (mandatory)
        # proxy-user: the username if behind a proxy (optional, default to empty)
        # proxy-password: the password if behind a proxy (optional, default to empty)
        # proxy-url: the proxy url (optional, default to empty)
        # Service-Type: the service type (CDP4 or WSP, default to 'CDP4')



