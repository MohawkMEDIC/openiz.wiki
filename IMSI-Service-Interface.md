## IMSI Service Contract

*Note:* The {resourceType} parameter for all operations are defined here: [IMSI Schema Definition](http://openiz.org/artifacts/0.9.7/imsi/)

<table class="table table-bordered" border="1">
        <thead><tr><th>Resource</th><th>Operation</th><th>Description</th></tr></thead>
        <tbody>
            <tr>
                <td rowspan="2">/</td>
                <td>OPTIONS</td>
                <td>
                    Gets the operations that each resource in this IMS instance supports.
                </td>
            </tr>
            <tr>
                <td>PING</td>
                <td>
                    Performs a minimal PING request to test service uptime
                </td>
            </tr>
            <tr>
                <td rowspan="1">/?xsd={schemaId}</td>
                <td>GET</td>
                <td>
                    Get the schema
                </td>
            </tr>
            <tr>
                <td rowspan="3">/{resourceType}</td>
                <td>GET</td>
                <td>
                    Performs a search for the specified resource, returning only current version items.
                </td>
            </tr>
            <tr>
                <td>HEAD</td>
                <td>
                    Searches for the specified resource and returns only the HEADer metadata
                </td>
            </tr>
            <tr>
                <td>POST</td>
                <td>
                    Creates the resource. If the resource already exists, then a 409 is thrown
                </td>
            </tr>
            <tr>
                <td rowspan="6">/{resourceType}/{id}</td>
                <td>GET</td>
                <td>
                    Retrieves the current version of the specified resource from the IMS.
                </td>
            </tr>
            <tr>
                <td>HEAD</td>
                <td>
                    Retrieves only the metadata of the specified resource
                </td>
            </tr>
            <tr>
                <td>PATCH</td>
                <td>
                    Updates the specified resource according to the instructions in the PATCH file
                </td>
            </tr>
            <tr>
                <td>PUT</td>
                <td>
                    Updates the specified resource. If the resource does not exist than a 404 is thrown
                </td>
            </tr>
            <tr>
                <td>POST</td>
                <td>
                    Creates or updates a resource. That is, creates the resource if it does not exist, or updates it if it does
                </td>
            </tr>
            <tr>
                <td>DELETE</td>
                <td>
                    Deletes the specified resource from the IMS instance
                </td>
            </tr>
            <tr>
                <td rowspan="1">/{resourceType}/{id}/history</td>
                <td>GET</td>
                <td>
                    Gets a complete history of all changes made to the specified resource
                </td>
            </tr>
            <tr>
                <td rowspan="1">/{resourceType}/{id}/history/{versionId}</td>
                <td>GET</td>
                <td>
                    Retrieves a specific version of the specified resource
                </td>
            </tr>
            <tr>
                <td rowspan="1">/{resourceType}/{id}/patch</td>
                <td>GET</td>
                <td>
                    Returns a list of patches for the specified resource
                </td>
            </tr>
            <tr>
                <td rowspan="1">/time</td>
                <td>GET</td>
                <td>
                    Get the current time
                </td>
            </tr>
        </tbody>
    </table>