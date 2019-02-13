The Data Integration Engine is responsible for providing a common point of access to the distributed storage of ACTIVAGE data. It is based on the following mechanisms:
* Query orchestration
* Data source crawling
* Indexing

The following table summarizes the web information needed to access the supported services of the Data Integration Engine API:

| Attribute | Value |
| -------- | -------- |
| Base URL     | /dataIntegrationEngine     |
| Method     | POST     |
| Headers      | Content-Type: application/json     |
| Sub-services |  /getSchema  	<br /> /query <br /> /createIndex <br /> /updateIndex <br /> /deleteIndex|
