# boot-vault-demo 
## basic notes:

      vault local setup
      ---------------
      1) https://developer.hashicorp.com/vault/install and configure bin path
      
      2) check version -- and configuration
      vault version 
      
      3) start vault server - 
      vault server -dev -dev-root-token-id="root"
      
      4) login into server
      vault login root
      
      5) for UI - use password root as mentioned it in above command.
       http://127.0.0.1:8200
      
      
      vault kv get -mount="secret" "vault-demo/db"
      
      set VAULT_ADDR=https://127.0.0.1:8200
      
      
      
      spring boot integration :
      1) add cloud vault dependency
      2) use below configuation.
      spring.cloud.vault.uri=http://127.0.0.1:8200
      spring.cloud.vault.kv.enabled=true
      spring.cloud.vault.token=root
      spring.config.import=vault://secret/awscreds,vault://appsecret/vault-demo/db
      
      here secret/awscreds or appsecret/vault-demo/db are paths of props [kv pairs]
      
      secret/awscreds => secret -name of vault engine and awscreds path of props[kv]
      vault://appsecret/vault-demo/db  => appsecret -engine name  and vault-demo/db path of props
      
      
      When you login into vault -- you will find 2 inbuilt vault engine created- in version : Vault v1.21.1 
      You can create custom engine and path of props based on your requirements.
      
      
      So spring.config.import=vault://<full-secret-path>
      full-secret-path=<enginename>/<secret-path>
