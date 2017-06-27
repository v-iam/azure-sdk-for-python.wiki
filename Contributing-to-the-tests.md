# Table of contents

- [Overview](#overview)
- [Authenticate](#authenticate)

  - [Get a token with Azure Directory user/password](#get-a-token-with-azure-directory-userpassword)
  - [Get a token with Active Directory application and service principal](#get-a-token-with-active-directory-application-and-service-principal)

- [Using the Azure Python SDK framework](#using-the-azure-python-sdk-framework)

  - [Test env for Python beginners](#test-env-for-python-beginners)
  - [Write the tests](#write-the-tests)
  - [Launch the tests](#launch-the-tests)

# Overview

This page is to help you write tests for Azure Python SDK when these tests require Azure HTTP requests.
Our test framework rests upon on a HTTP recording system ([vcr.py](https://pypi.python.org/pypi/vcrpy)).
We will describe:
- How to authenticate to Azure, in order to be able to record HTTP requests
- How to write tests using our Python utility classes

# Authenticate

You have several ways to authenticate to Azure.
To be able to use the test framework,
you must use an authentication which gives you a token:
- OAuth authentication using Azure Active Directory user/password
- OAuth authentication using Active Directory application and service principal

Certificate authentication does not allow you to record HTTP queries for testing.

For ARM tests, you can use either of the two authentication systems.
For ASM legacy tests, you *must* authenticate using AAD user/password.

## Get a token with Azure Directory user/password

1. Connect to the [Azure Classic Portal](https://manage.windowsazure.com/) with your admin account.
2. Create a user in your default AAD https://azure.microsoft.com/en-us/documentation/articles/active-directory-create-users/
   **You must NOT activate Multi-Factor Authentication!**
3. Go to Settings - Administrators.
4. Click on *Add* and enter the email of the new user.
   Check the checkbox of the subscription you want to test with this user.
5. Login to Azure Portal with this new user to change the temporary password to a new one.
   You will not be able to use the temporary password for OAuth login.

You are now able to log in Python using OAuth. You can test with this code:
```python
from azure.common.credentials import UserPassCredentials
credentials = UserPassCredentials(
    'user@domain.com',     # Your new user
    'my_smart_password',   # Your password
)
```

## Get a token with Active Directory application and service principal

Follow this detailed link: https://azure.microsoft.com/en-us/documentation/articles/resource-group-create-service-principal-portal/

At this point, you must have:

* Your client id. Found in the "client id" box in the "Configure" page of your application in the Azure portal
* Your secret key. Generated when you have created the application.
  You cannot show the key after creation.
  If you've lost the current key,
  you must create a new one in the "Configure" page of your application.
* You AD tenant id. It's an UUID (e.g. ABCDEFGH-1234-ABCD-1234-ABCDEFGHIJKL) which point to the AD containing your application.
  You will found it in the URL when you are in the Azure portal in your AD, or in the "view endpoints" in any of the given url.

You are now able to log in Python using OAuth. You can test with this code:
```python
from azure.common.credentials import ServicePrincipalCredentials

credentials = ServicePrincipalCredentials(
    client_id =  'ABCDEFGH-1234-ABCD-1234-ABCDEFGHIJKL',
    secret = 'XXXXXXXXXXXXXXXXXXXXXXXX',
    tenant = 'ABCDEFGH-1234-ABCD-1234-ABCDEFGHIJKL'
)
```

# Using the Azure Python SDK test framework

## Test environment for Python beginners

1.  If you don't already have it, install Python:
  
    - Windows: https://www.python.org/downloads/
    - Ubuntu/Debian `sudo apt-get install python3`
    - RHEL/CentOS `sudo yum install python3`

  Python is also available in Bash for Windows natively.

2.  We recommend using a [virtual environment](https://docs.python.org/3/tutorial/venv.html) to run the tests, but it's not mandatory.
    You can initialize a virtual environment this way:

    ```
    pip install virtualenv
    virtualenv mytestenv
    cd mytestenv

    ./Scripts/activate # PowerShell
    source ./bin/acticate #Linux
    ```

3.  Clone the repository.

    ```
    git clone https://github.com/Azure/azure-sdk-for-python.git
    ```

4.  Install the dependencies using pip.

    ```
    cd azure-sdk-for-python
    pip install -r requirements.txt
    pip install nose # Test launcher
    ```

## Write the tests

There are two test formats:
legacy tests, which use a test framework
situated within the Azure SDK itself,
and tests based on the [`azure-devtools`](https://pypi.python.org/pypi/azure-devtools) package.

### Legacy tests

Tests from before the existence of `azure-devtools`
are located in three folders:
* azure-mgmt/tests
* azure-servicebus/tests
* azure-servicemanagement-legacy/tests

These folders are designed the same:
- A `testsettings_local.json` : Recording configuration file
- A `mgmt_settings_fake.py`   : Azure mock configuration file
- A `mgmt_settings_real.py`   : Azure real configuration file (not in the repository)
- A `<libtype>_testcase.py`   : Common code of the tests
- Several `test_<file>.py`    : Test files themselves

The `testsettings_local.json` specifies a mode for HTTP recordings,
which allow the tests to be run offline.
The file must have this form:
```json
{
    "mode" : "Playback"
}
```
Valid values are:
* Playback : Use the recordings on disk to test (i.e. offline mock mode). Use configuration from `mgmt_settings_fake.py`
* Live     : Connect directly to azure. Use configuration from `mgmt_settings_real.py`
* Record   : Connect directly to azure and record HTTP queries/answers. Use configuration from `mgmt_settings_real.py`

The recordings are saved in the `recordings` subfolder.

The `mgmt_settings_real.py` file should start from a copy of `mgmt_settings_fake.py`.
Then, replace every fake setting with a real one.
In particular, change the `get_credentials()` function
to return the credentials object you got in the [Authenticate](#authenticate) section.
**`mgmt_settings_real.py` is not intended to be committed since it contains your actual credentials. To prevent this, it is included in `.gitignore`.**

Legacy tests use the `@record` decorator to indicate that
HTTP requests and responses should be recorded to or replayed from a file.
Use the decorator like this:
```python
@record
def test_usage(self):
    usages = list(self.compute_client.usage.list(self.region))
    self.assertGreater(len(usages), 0)
```

### Tests using azure-devtools

The preferred way to write new tests
is to use the `scenario_tests` subpackage of the
[`azure-devtools`](https://pypi.python.org/pypi/azure-devtools) package.
This package abstracts out some common functionality
that is shared with the [azure-cli](https://github.com/Azure/azure-cli) test suite.
Code in the [`azure-sdk-testutils/devtools_testutils`](azure-sdk-testutils/devtools_testutils) directory
serves as a layer providing backward compatibility and SDK-specific functionality
on top of that provided by `azure-devtools`.
That directory also has its own copies of the `mgmt_settings_fake.py`
and `testsettings_local` files,
though the latter uses Python's ConfigParser format rather than JSON.

Legacy tests and `azure-devtools`-based tests differ in the following ways:
1.  Tests using `azure-devtools` are located in the `tests` dir
    alongside the modules they test, e.g. `azure-mgmt-storage/tests`,
    rather than being lumped together in a single directory.
2.  Tests using `azure-devtools` do not use the `@record` decorator.
    They will have recording functionality
    by virtue of being subclasses of `azure-devtools`'s `ReplayableTest` class.
3.  Newer tests use `azure-devtools`'s "preparers"
    to create auxiliary resources like resource groups and storage
    rather than doing this kind of work in the `setUp` method.
4.  `testsettings_local.json` is replaced by `testsettings_local.cfg`.
    Its single `live-mode` entry must be either `true` or `false`:
    `true` corresponds to `testsettings_local.json`'s "Record" mode,
    whereas `false` tries to run tests in "Playback" mode
    but falls back to live mode to produce new recordings
    if the required ones aren't available.

## Launch the tests

The current test launcher recommendation is [nose](https://pypi.python.org/pypi/nose/).
We built a nose alias script to simplify the launch of the tests:

```Shell
python ./azure_nosetests.py
```

This can be considered as an alias to the `nosetests` executable,
but it also adds all the azure packages to `sys.path`
to ensure that the tests can access them.

Example:
```Shell
python ./azure_nosetests.py --tests=azure-mgmt/tests/test_mgmt_apps.py
```

Make sure that there is a `setup.cfg` at the root of the repo to set
the [nose parameters](http://nose.readthedocs.io/en/latest/api/commands.html).
