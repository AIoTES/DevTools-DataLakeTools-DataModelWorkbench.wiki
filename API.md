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

Each supported sub-service is described in detail below

<table>
<thead>
    <tr>
        <th>/getSchema</th>
    </tr>
</thead>
<tbody>
    <tr>
        <td>Returns the schema of the ACTIVAGE data model, or of selected parts. This is useful for peeking at the schema of specific entities, or the whole data model, in order to know how to write a desired query.</td>
    </tr>

    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Input</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre> <code>
{ 
    "type": "object", 
    "properties": { 
        "entity": { 
            "type": "string", 
            "description": "The name of an entity (or expression) whose schema to return. Can be empty to return the full schema." 
        } 
    } 
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{
  "entity": "env_sensors"
}


                                        </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Output</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre><code>
{
    "type": "object",
    "description": "The structure of the schema for the requested entity."
}

                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{ 
    "env_sensors": { 
        "type": "object", 
        "properties": { 
            "timestamp": { 
                "type": "string", 
                "description": "The measurement's timestamp." 
            }, 
            "dsID": {
                "type": "string", 
                "description": "The ID of the DS for which the measurement was taken." 
            }, 
            "unitID": { 
                "type": "string", 
                "description": "The ID of the deployment unit in which the measurement was taken." 
            }, 
            "temperature": { 
                "type": "number", 
                "description": "The measured temperature." 
            }, 
            "humidity": { 
                "type": "number", 
                "description": "The measurement humidity." 
            }, 
            "luminosity": { 
                "type": "number", 
                "description": "The measurement luminosity." 
            } 
        } 
    } 
}
                                    </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
</tbody>
</table>
