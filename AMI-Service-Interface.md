## Administrative Management Interface 

<table class="table table-bordered" border="1">
        <thead><tr><th>Resource</th><th>Operation</th><th>Description</th></tr></thead>
        <tbody>
            <tr>
                <td rowspan="2">/</td>
                <td>OPTIONS</td>
                <td>
                    Gets options for the AMI service.
                    Returns options for the AMI service.
                </td>
            </tr>
            <tr>
                <td>PING</td>
                <td>
                    Ping the service to determine up/down
                </td>
            </tr>
            <tr>
                <td rowspan="1">/?xsd={schemaId}</td>
                <td>GET</td>
                <td>
                    Gets the schema for the administrative interface.
                    The id of the schema to be retrieved.Returns the administrative interface schema.
                </td>
            </tr>
            <tr>
                <td rowspan="2">/alert</td>
                <td>GET</td>
                <td>
                    Gets a list of alert for a specific query.
                    Returns a list of alert which match the specific query.
                </td>
            </tr>
            <tr>
                <td>POST</td>
                <td>
                    Creates an alert.
                    The alert message to be created.Returns the created alert.
                </td>
            </tr>
            <tr>
                <td rowspan="2">/alert/{alertId}</td>
                <td>GET</td>
                <td>
                    Gets a specific alert.
                    The id of the alert to retrieve.Returns the alert.
                </td>
            </tr>
            <tr>
                <td>PUT</td>
                <td>
                    Updates an alert.
                    The id of the alert to be updated.The alert containing the updated information.Returns the updated alert.
                </td>
            </tr>
            <tr>
                <td rowspan="2">/applet</td>
                <td>GET</td>
                <td>
                    Gets a list of applets for a specific query.
                    Returns a list of applet which match the specific query.
                </td>
            </tr>
            <tr>
                <td>POST</td>
                <td>
                    Creates an applet.
                    The pak data.Returns the created applet manifest info.
                </td>
            </tr>
            <tr>
                <td rowspan="4">/applet/{appletId}</td>
                <td>GET</td>
                <td>
                    Gets a specific applet.
                    The id of the applet to retrieve.Returns the applet.
                </td>
            </tr>
            <tr>
                <td>DELETE</td>
                <td>
                    Deletes an applet.
                    The id of the applet to be deleted.Returns the deleted applet.
                </td>
            </tr>
            <tr>
                <td>HEAD</td>
                <td>
                    Return just the headers of the applet id
                </td>
            </tr>
            <tr>
                <td>PUT</td>
                <td>
                    Updates an applet.
                    The id of the applet to be updated.The applet containing the updated information.Returns the updated applet.
                </td>
            </tr>
            <tr>
                <td rowspan="1">/applet/{appletId}/pak</td>
                <td>GET</td>
                <td>
                    Downloads the applet.
                    The applet identifier.Stream.
                </td>
            </tr>
            <tr>
                <td rowspan="2">/application</td>
                <td>GET</td>
                <td>
                    Gets a list applications for a specific query.
                    Returns a list of application which match the specific query.
                </td>
            </tr>
            <tr>
                <td>POST</td>
                <td>
                    Creates a security application.
                    The security application to be created.Returns the created security application.
                </td>
            </tr>
            <tr>
                <td rowspan="3">/application/{applicationId}</td>
                <td>GET</td>
                <td>
                    Gets a specific application.
                    The id of the application to retrieve.Returns the application.
                </td>
            </tr>
            <tr>
                <td>DELETE</td>
                <td>
                    Deletes an application.
                    The id of the application to be deleted.Returns the deleted application.
                </td>
            </tr>
            <tr>
                <td>PUT</td>
                <td>
                    Updates an application.
                    The id of the application to be updated.The application containing the updated information.Returns the updated application.
                </td>
            </tr>
            <tr>
                <td rowspan="2">/assigningAuthority</td>
                <td>GET</td>
                <td>
                    Gets a list of assigning authorities for a specific query.
                    Returns a list of assigning authorities which match the specific query.
                </td>
            </tr>
            <tr>
                <td>POST</td>
                <td>
                    Creates an assigning authority.
                    The assigning authority to be created.Returns the created assigning authority.
                </td>
            </tr>
            <tr>
                <td rowspan="3">/assigningAuthority/{assigningAuthorityId}</td>
                <td>GET</td>
                <td>
                    Gets a specific assigning authority.
                    The id of the assigning authority to retrieve.Returns the assigning authority.
                </td>
            </tr>
            <tr>
                <td>DELETE</td>
                <td>
                    Deletes an assigning authority.
                    The id of the assigning authority to be deleted.Returns the deleted assigning authority.
                </td>
            </tr>
            <tr>
                <td>PUT</td>
                <td>
                    Updates an assigning authority.
                    The id of the assigning authority to be updated.The assigning authority containing the updated information.Returns the updated assigning authority.
                </td>
            </tr>
            <tr>
                <td rowspan="1">/audit</td>
                <td>POST</td>
                <td>
                    Create audit in the IMS' audit repository
                </td>
            </tr>
            <tr>
                <td rowspan="1">/certificate</td>
                <td>GET</td>
                <td>
                    Gets a list of certificates.
                    Returns a list of certificates.
                </td>
            </tr>
            <tr>
                <td rowspan="1">/certificate/{id}</td>
                <td>GET</td>
                <td>
                    Gets a specific certificate.
                    The id of the certificate to retrieve.Returns the certificate.
                </td>
            </tr>
            <tr>
                <td rowspan="1">/certificate/{id}/revokeReason/{reason}</td>
                <td>DELETE</td>
                <td>
                    Deletes a specified certificate.
                    The id of the certificate to be deleted.The reason the certificate is to be deleted.Returns the deletion result.
                </td>
            </tr>
            <tr>
                <td rowspan="1">/changepassword/{id}</td>
                <td>PUT</td>
                <td>
                    Changes the password of a user.
                    The id of the user whose password is to be changed.The new password of the user.Returns the updated user.
                </td>
            </tr>
            <tr>
                <td rowspan="2">/codeSystem</td>
                <td>GET</td>
                <td>
                    Gets the code systems.
                    Returns a list of code systems.
                </td>
            </tr>
            <tr>
                <td>POST</td>
                <td>
                    Creates the code system.
                    The code system.Returns the created code system.
                </td>
            </tr>
            <tr>
                <td rowspan="3">/codeSystem/{codeSystemId}</td>
                <td>GET</td>
                <td>
                    Gets the code system.
                    The code system identifier.Returns a code system.
                </td>
            </tr>
            <tr>
                <td>DELETE</td>
                <td>
                    Deletes the code system.
                    The code system identifier.Returns the deleted code system.
                </td>
            </tr>
            <tr>
                <td>PUT</td>
                <td>
                    Updates the code system.
                    The code system identifier.The code system.Return the updated code system.
                </td>
            </tr>
            <tr>
                <td rowspan="1">/crl</td>
                <td>GET</td>
                <td>
                    Gets the certificate revocation list.
                    Returns the certificate revocation list.
                </td>
            </tr>
            <tr>
                <td rowspan="2">/csr</td>
                <td>GET</td>
                <td>
                    Gets a list of submitted certificate signing requests.
                    Returns a list of certificate signing requests.
                </td>
            </tr>
            <tr>
                <td>POST</td>
                <td>
                    Submits a specific certificate signing request.
                    The certificate signing request.Returns the submission result.
                </td>
            </tr>
            <tr>
                <td rowspan="1">/csr/{certId}</td>
                <td>DELETE</td>
                <td>
                    Rejects a specified certificate signing request.
                    The id of the certificate signing request to be rejected.The reason the certificate signing request is to be rejected.Returns the rejection result.
                </td>
            </tr>
            <tr>
                <td rowspan="2">/csr/{id}</td>
                <td>GET</td>
                <td>
                    Gets a specific certificate signing request.
                    The id of the certificate signing request to be retrieved.Returns the certificate signing request.
                </td>
            </tr>
            <tr>
                <td>PUT</td>
                <td>
                    Accepts a certificate signing request.
                    The id of the certificate signing request to be accepted.Returns the acceptance result.
                </td>
            </tr>
            <tr>
                <td rowspan="2">/device</td>
                <td>GET</td>
                <td>
                    Gets a list of devices.
                    Returns a list of devices.
                </td>
            </tr>
            <tr>
                <td>POST</td>
                <td>
                    Creates a device in the IMS.
                    The device to be created.Returns the newly created device.
                </td>
            </tr>
            <tr>
                <td rowspan="3">/device/{deviceId}</td>
                <td>GET</td>
                <td>
                    Gets a specific device.
                    The id of the security device to be retrieved.Returns the security device.
                </td>
            </tr>
            <tr>
                <td>DELETE</td>
                <td>
                    Deletes a device.
                    The id of the device to be deleted.Returns the deleted device.
                </td>
            </tr>
            <tr>
                <td>PUT</td>
                <td>
                    Updates a device.
                    The id of the device to be updated.The device containing the updated information.Returns the updated device.
                </td>
            </tr>
            <tr>
                <td rowspan="2">/extensionType</td>
                <td>GET</td>
                <td>
                    Gets the extension types.
                    Returns a list of extension types.
                </td>
            </tr>
            <tr>
                <td>POST</td>
                <td>
                    Creates the type of the extension.
                    Type of the extension.Returns the created extension type.
                </td>
            </tr>
            <tr>
                <td rowspan="3">/extensionType/{extensionTypeId}</td>
                <td>GET</td>
                <td>
                    Gets the type of the extension.
                    The extension type identifier.Returns the extension type, or null if no extension type is found.
                </td>
            </tr>
            <tr>
                <td>DELETE</td>
                <td>
                    Deletes the type of the extension.
                    The extension type identifier.Returns the deleted extension type.
                </td>
            </tr>
            <tr>
                <td>PUT</td>
                <td>
                    Updates the type of the extension.
                    The extension type identifier.Type of the extension.Returns the updated extension type.
                </td>
            </tr>
            <tr>
                <td rowspan="1">/log</td>
                <td>GET</td>
                <td>
                    Get log files on the server and their sizes
                </td>
            </tr>
            <tr>
                <td rowspan="1">/log/{logId}</td>
                <td>GET</td>
                <td>
                    Gets the specific log file
                </td>
            </tr>
            <tr>
                <td rowspan="2">/policy</td>
                <td>GET</td>
                <td>
                    Gets a list of policies.
                    Returns a list of policies.
                </td>
            </tr>
            <tr>
                <td>POST</td>
                <td>
                    Creates a security policy.
                    The security policy to be created.Returns the newly created security policy.
                </td>
            </tr>
            <tr>
                <td rowspan="3">/policy/{policyId}</td>
                <td>GET</td>
                <td>
                    Gets a specific security policy.
                    The id of the security policy to be retrieved.Returns the security policy.
                </td>
            </tr>
            <tr>
                <td>DELETE</td>
                <td>
                    Deletes a security policy.
                    The id of the policy to be deleted.Returns the deleted policy.
                </td>
            </tr>
            <tr>
                <td>PUT</td>
                <td>
                    Updates a policy.
                    The id of the policy to be updated.The policy containing the updated information.Returns the updated policy.
                </td>
            </tr>
            <tr>
                <td rowspan="2">/role</td>
                <td>GET</td>
                <td>
                    Gets a list of security roles.
                    Returns a list of security roles.
                </td>
            </tr>
            <tr>
                <td>POST</td>
                <td>
                    Creates a security role.
                    The security role to be created.Returns the newly created security role.
                </td>
            </tr>
            <tr>
                <td rowspan="3">/role/{roleId}</td>
                <td>GET</td>
                <td>
                    Gets a specific security role.
                    The id of the security role to be retrieved.Returns the security role.
                </td>
            </tr>
            <tr>
                <td>DELETE</td>
                <td>
                    Deletes a security role.
                    The id of the role to be deleted.Returns the deleted role.
                </td>
            </tr>
            <tr>
                <td>PUT</td>
                <td>
                    Updates a role.
                    The id of the role to be updated.The role containing the updated information.Returns the updated role.
                </td>
            </tr>
            <tr>
                <td rowspan="2">/sherlock</td>
                <td>GET</td>
                <td>
                    Gets a server diagnostic report.
                    The diagnostic report to be created.Returns the created diagnostic report.
                </td>
            </tr>
            <tr>
                <td>POST</td>
                <td>
                    Creates a diagnostic report.
                    The diagnostic report to be created.Returns the created diagnostic report.
                </td>
            </tr>
            <tr>
                <td rowspan="2">/tfa</td>
                <td>GET</td>
                <td>
                    Gets the list of TFA mechanisms.
                    Returns a list of TFA mechanisms.
                </td>
            </tr>
            <tr>
                <td>POST</td>
                <td>
                    Creates a request that the server issue a reset code
                </td>
            </tr>
            <tr>
                <td rowspan="2">/user</td>
                <td>GET</td>
                <td>
                    Gets a list of security users.
                    Returns a list of security users.
                </td>
            </tr>
            <tr>
                <td>POST</td>
                <td>
                    Creates a security user.
                    The security user to be created.Returns the newly created security user.
                </td>
            </tr>
            <tr>
                <td rowspan="3">/user/{userId}</td>
                <td>GET</td>
                <td>
                    Gets a specific security user.
                    The id of the security user to be retrieved.Returns the security user.
                </td>
            </tr>
            <tr>
                <td>DELETE</td>
                <td>
                    Deletes a security user.
                    The id of the user to be deleted.Returns the deleted user.
                </td>
            </tr>
            <tr>
                <td>PUT</td>
                <td>
                    Updates a security user.
                    The id of the security user to be retrieved.The user containing the updated information.Returns the security user.
                </td>
            </tr>
        </tbody>
    </table>