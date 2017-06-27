# Porting legacy tests to use azure-devtools

This document describes how to port the legacy tests in the following locations:

*   azure-mgmt/tests
*   azure-servicebus/tests
*   azure-servicemanagement-legacy/tests

to use the azure-devtools framework.
If you're trying to write new tests, disregard this document!
Read [[Contributing-to-the-tests]] instead.

## Locations of already-ported tests

There are `azure-devtools`-compatible tests in at least the following locations:

*   `azure-mgmt-storage`
*   `azure-mgmt-media`
*   `azure-mgmt-containerregistry`

## Porting a test

For an example of the changes necessary to port a legacy test to use `azure-devtools`,
see [this diff](https://github.com/Azure/azure-sdk-for-python/pull/1226/files#diff-109cd65555334f81fa8d08aca58e1a0d)
of the `test_mgmt_containerregistry.py` file.
What follows is a list of the notable changes therein.

1.  **Add new imports**: from `devtools_testutils`,
    import the base class `AzureMgmtTestCase`
    as well as the preparers for any necessary auxiliary resources
    needed for the test, such as `ResourceGroupPreparer`.
2.  (Maybe) **Add a fake resource** for use in playback mode:
    when running in live mode,
    preparers will give you a model object such as `StorageAccount`
    representing an Azure resource.
    In recording mode, you can inject a fake object,
    with any attributes necessary for the test,
    to the preparer so that the tests can still run.
    Some tests may not need this.
3.  **Remove auxiliary resource creation** from `setUp()`.
    It is now handled by `azure-devtools`'s preparers.
4.  **Add decorators and arguments for preparers** to test methods.
    Here is an example of a preparer decorator
    on a method of a test case illustrating most of its features:

    ```python
    @ResourceGroupPreparer(parameter_name='rsrc_group',
                           playback_fake_resource=FAKE_RESOURCE_GROUP)
    def test_something(self, rsrc_group):
        self.assertEqual(rsrc_group.name, 'test_group')
    ```

    The keyword arguments to this decorator have the following effects:

    *  `parameter_name` provides the name of the parameter
        via which the created resource will be made available to the decorated function.
        Here, the created resource group will be passed into `test_something`
        as the `rsrc_group` parameter.
    *  `playback_fake_resource` allows you to pass in a mock object
        that will represent the resource in playback mode,
        as described in item 2 above.
        Here we pass in a constant named `FAKE_RESOURCE_GROUP`
        which has been created to have a `name` attribute
        so that the test can run on it.

5.  **Update attribute references** for auxiliary resources.
    Since those resources are passed in as parameters by the preparers
    instead of assigned to attributes of `self` in `setUp()`,
    any references to them need to be changed to reflect that.
    
