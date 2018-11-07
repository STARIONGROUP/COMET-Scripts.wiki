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

# Session Management
A couple of functions are provided to manage the user session.

    service = Cdp4Service('user', 'pass', 'https://cdp4service.com')
    
    # The following loads an iteration based on:
    #     the engineering-model shortname, 
    #     the iteration-number and 
    #     the domain-of-expertise for the current user
    iteration = service.LoadIteration('<model-shortname>', <iteration-number>, '<domain-shortname>')

    # This refreshes the data of the current session
    service.Refresh()

    # This reloads the data of the current session
    service.Reload()

    # This closes the current session by emptying the loaded data
    service.CloseSession()

# Reading Engineering-Model Data
To read engineering-model data an iteration shall be loaded first.
All functions in the API is based on the "**model-code**" of the object which are also used in Excel.

    service = Cdp4Service('user', 'pass', 'https://cdp4service.com')
    iteration = service.LoadIteration('model', 1, 'SYS')

    # Getting an element-definition or element-usage object
    # An element-definition (ED) code is just its short-name
    # An element-usage (EU) code is defined as <ED-shortname>.<EU-shortname>
    element = service.Read.GetElementByModelCode(iteration, 'element.code')

    # Getting a Parameter, ParameterOverride or ParameterSubscription (if <get-domain-value> is true)
    # If <get-domain-value> is true the subscription of the current domain will always be returned if it exists.
    # otherwise the parameter or override is returned
    parameter = service.Read.GetParameterByModelCode(iteration, 'parameter.code', <get-domain-value>)

    # Getting a ParameterValueSet, ParameterOverrideValueSet or ParameterSubscriptionValueSet (if <get-domain-value> is true)
    # If <get-domain-value> is true the ParameterSubscriptionValueSet of the current domain will always be returned if it exists.
    # otherwise the ParameterValueSet or ParameterOverrideValueSet is returned
    valueset = service.Read.GetValueSetByModelCode(iteration, 'value-set.code', <get-domain-value>)

    # Getting the actual-value of a value-set for the current domain 
    # the value from a subscription is always returned if it exists
    value = service.Read.GetDomainActualValue(iteration, 'value-set.code')

    # Getting the manual-value of a value-set for the current domain 
    # the value from a subscription is always returned if it exists
    value = service.Read.GetDomainManualValue(iteration, 'value-set.code')

    # Getting the computed-value of a value-set for the current domain 
    # the value from a subscription is always returned if it exists
    value = service.Read.GetDomainComputedValue(iteration, 'value-set.code')

    # Getting the computed-value of a value-set for the current domain 
    # the value from a subscription is always returned if it exists
    value = service.Read.GetDomainReferencedValue(iteration, 'value-set.code')

    # Getting the published-value of a value-set
    value = service.Read.GetDomainPublishedValue(iteration, 'value-set.code')


# Exploring an object

More information can be retrieved from the returned objects by navigating into them. These objects follow the ECSS-E-TM-10-25A data-model which information can be obtained from ESA by following the instructions in the following page [https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/wiki/ECSS-E-TM-10-25A-Annex-A](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/wiki/ECSS-E-TM-10-25A-Annex-A)
    
    

