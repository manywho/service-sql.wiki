> [Wiki](Home) ▸ **Configuration**

#### Configuration

When installing the Service, you should use the following settings:

**Connection Uri**

> This service doesn't have a production url yet, but you can check how it works using the staging url:

`https://services-staging.manywho.com/api/sql/2`


**Configuration Values**

Name | Type | Required | Description
---- | ---- | :------: | -----------
Username | String | ✔ | Username for your database.
Host | String | ✔ | Host of your database (e.g. localhost, 0.tcp.ngrok.io, etc).
Port | Numeric | ✔ | Port of your database (e.g. 3306, 5432, etc).
Database Type| String | ✔ | Type of database (supported: postgresql, mysql and sqlserver)
Database Name| String | ✔ | Name of your database.
Database schema | String | ✔ | Database schema.
Password | Password | ✔ | Password for your database.
No SSL | Boolean | ✘ | Select true when your connection is not using SSL (default value is SSL connection).
Server Public Certificate | String | ✘ | Certificate for server verification.
