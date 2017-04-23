## How-To Configurations
This is a list of configuration examples to perform common tasks:

1. [[Read a CSV File|ReadCSV]]
1. [[Read a fixed Field Length Field File|ReadFLF]]
1. [[Get profile statistics from a CSV file|CSVProfile]]

## Use Cases

The Coyote DX toolkit was built in support of design and development activities relating to the integration of many different back office systems with each other and external SaaS / Cloud systems. The following are narratives and examples of how the toolkit was used in support of specific examples.

1. [[Purchasing System with a SaaS Application|PO-SAAS]] - Purchase orders needed to be read into the SaaS application to create Fulfillment records. This describes how the team used the toolkit to assist in discovery, documentation and prototyping the integration.

1. [[Database Sync with SaaS Instance|SaasSync]] - A batch job runs regularly, collecting updates to the SaaS instance and copies the data to a local database for comprehensive enterprise reporting. Reports run faster, archiving of data in the SaaS is more deliberate, data is more secure, traffic to the cloud is reduced, processing in the SaaS instance is reduced along with table sizes (due to aggressive archiving) which improves overall SaaS performance and data normalization between systems is improved. 

1. Running End to End Tests - A batch job reads from a CSV and uses CoyoteSN (and CoyoteWS) to place data into the system. A separate job runs later to retrieve data which has been processed by the system and the sub-systems with which it integrates. The data is then [[validated|Validators]] and [[Listeners]] generate test result reports.

1. Generating Test Data - The CoyoteDF tools are used to generate large volumes of test data to run through other batch jobs running integration tests. These jobs can generate extremely large test data sets very simply.

1. Performance/Load Tests - Combining CoyoteDF to generate endless test data and CoyoteWS, to invoke transactions, each job can execute 1X load testing with [[Listeners]] generating performance metrics. Multiple load test jobs are run to perform 2X, and better, load testing.
