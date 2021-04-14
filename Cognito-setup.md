Steg 1:
cd til server/instrstructure og kjør sls deploy.
Dette vil opprette en user pool i aws Cognito. 

Steg 2:
Logg inn på Amazon og finn Cognito. Velg 'Manage User Pools' og vel så 'webapp-user-pool'.
Kopier Pool Id øverst på siden. Denne må legges inn i settings.ts, erstatt den som allerede 
står som awsCognitoUserPoolId.

Steg 3: 
Tilbake på Cognito, trykk på App client settings. Under overskriften App client user-pool-client
finnes det en id, denne kopiseres inn under awsCognitoAppClientId i settings.ts.

Steg 4:
cd .. opp til server og kjør sls deploy igjen. 

Steg 5:
Tilbake på Amazon så må Enable Identity Providers: Cognito User Pool hakes av.

Steg 6:
Start sls offline og npm run serve som vanlig.