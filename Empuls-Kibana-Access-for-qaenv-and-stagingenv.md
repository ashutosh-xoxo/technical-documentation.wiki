You can access the logs via Kibana here https://empuls-kibana.xoxotest.net/app/discover#/ 
 
Please use the following user name and password for accessing Kibana logs.
user: devops
password: $HnU_pjq5c!hS9#g
 
 
You can search with the following query
kubernetes.container_name : "**empuls-etpauth-devtron**" and kubernetes.namespace_name : "qaenv" and log:"*.**rightnav.query.home_ui_birth_anniv_query_encoded**.*"
 
**empuls-etpauth-devtron** is the container name that can be seen on Devtron. PFA

<img width="664" alt="image" src="https://user-images.githubusercontent.com/99478003/170190408-34700cb0-636d-4162-81d4-20b92845a2fc.png">


qaenv is the environment name. Currently, qaenv and stagingenv are the only ones supported. Sodyam will inform us once the production setup is done.
 
rightnav.query.home_ui_birth_anniv_query_encoded is the search term used. You can search any other text using query log: "*.{any_search_term}.*". If you feel any log is missing you can find those using View Surrounding Logs. You can save the search to access later. PFA

<img width="639" alt="image" src="https://user-images.githubusercontent.com/99478003/170197398-e12dce62-e3f4-4c8f-bfe6-2c154a11d9f8.png">

You can access the saved searches from here https://empuls-kibana.xoxotest.net/app/management/kibana/objects

<img width="634" alt="image" src="https://user-images.githubusercontent.com/99478003/170197510-c1077ff0-73c1-44b5-8926-2754833ae719.png">


