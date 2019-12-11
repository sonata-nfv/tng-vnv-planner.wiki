The Planner acts as the main manager for the V&V test requests. It is responsible for test plans management, sequencing, and triggering requests of the corresponding test requests. Although the Planner is responsible for coordinating overall test activity, execution of individual test plans is given over to the [curator](https://github.com/sonata-nfv/tng-vnv-curator) and [executor](https://github.com/sonata-nfv/tng-vnv-executor) components. An outline of the Planner architecture is shown in [Architecture](Architecture).

The Planner's responsibilities are as follows:

* Accept new package notification.
* Find Test Descriptors (TDs) that match Network Service Descriptors (NSDs) received in new packages.
* Find NSDs that match TDs received in new packages.
* Generate a test plan for each (NSD,TD) pair.
* Send a test plan execution request to Curator.
    * Optional parameter that allows the deployment of the execution probes containers in other machines than the V&V's.
    * Optional parameter to choose on which Service Platform the service will be instantiated.
    * Optional parameter to test the service associated policies using the V&V.
* Accept test-plans status updates from Curator.
* Accept changes in the plans’ sorting.
* Accept ad hoc new test plans requests.
* Accept deletion of existing test plans.


The tests displayed in the [portal](https://github.com/sonata-nfv/tng-portal) are retrieved from the [catalogue](https://github.com/sonata-nfv/tng-rep), and every execution (test instance) generates a test set composed of one or many Test Plans (test descriptor ID, service descriptor ID) pair depending on the involving tests/services/testing_tags defined in the catalogue.
For every test plan the executor launches a set of probes storing the results in the test result [repository](https://github.com/sonata-nfv/tng-rep).