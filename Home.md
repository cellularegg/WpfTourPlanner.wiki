# WpfTourPlanner Wiki
## Initial Setup Guide
1. Clone the Project: (`git clone https://github.com/cellularegg/WpfTourPlanner.git`)
1. Setup PostgreSQL Database (I would recommend using Docker [postges docker image](https://hub.docker.com/_/postgres/))
1. Create a database for the tour planner and create the tables Tour and TourLog ([create scripts](https://github.com/cellularegg/WpfTourPlanner/tree/main/scripts))
1. Edit the App.config (located in ./WpfTourPlanner/App.config) to according to your configuration
1. Add the MapQuest API key to your user environment variables with the key defined in the App.config
1. Now you should be able to use the tour planner

Note that the UPW App can only use the configuration provided by the App.config in the GitHub repo. If you wish to test the installed version, your setup must be compatible with the default configuration.


## App.config elements
In the App.config all settings are stored. The following keys are expected under `<appSettings>`:
* "**DalSqlAsselmbly**" The Assembly name of the data access layer which is loaded using reflection
* "**ExportFileName**" The file name of the export file (a .json file)
* "**SummaryReportFileName**" The file name of the summary report including all tours
* "**WorkingDirectory**" The directory where the images of newly created tours are saved
* "**MapQuestEnvironmentVarName**" The environment variable name of the environment variable containing the MapQuest API key. The API key is stored as an environment variable so I can release working UWP Apps while keeping my API key a secret.
Additionally configuration for log4net see [official documentation](https://logging.apache.org/log4net/release/manual/configuration.html)