 1. Get the configurations and set values for the session :
 
    ```
    PluginConfig config = PluginConfigManager.getConfig();
    config.setEnableEncryption(false);
    Pair<OltPublicKey, OltPrivateKey> keys = OltSymmetricKeyHandler.generateBaseKeyPair();
    Key secretKey = OltSymmetricKeyHandler.generateSecretKey();
    config.setKeys(keys);
    config.setSecretKey64(OltSymmetricKeyHandler.secretKeyToBase64String(secretKey));
    ```

 2. Initialize `EduBriteConnector` 
 
    ```
    EduBriteConnectorFactory.getInstance().getConnector().disconnect();
    EduBriteConnector connector = EduBriteConnectorFactory.getInstance().getConnector();
    connector.connect();
    ```
 3. Set application user for permissions. This user’s permission will be used for request.  Typically siteadmin username can be used.
 
    ```
    PluginConfigManager.getInstance().setApplicationUser(new User("<userName>"));
    ```
 4. Call the required Api using the connector.
 
    ```
    String response = connector.userSvc().get("<username>");
    ```