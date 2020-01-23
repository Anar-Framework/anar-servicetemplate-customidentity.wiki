#### Welcome to the Service Template wiki!

#### Framework Setup Guide

```aidl

git clone https://github.com/Anar-Framework/anar-parent.git

cd anar-parent/script/setup/

bash setup.sh
```

the script will clone all the required libraries and modules.

open the parent repository in `intellij` as new existing project. 


#### Template Setup Guide

- take new copy of the `anar-servicetemaplate-customidentity` and rename it to your `servicename`
- Remove the git remote address `git remote remove origin`
- add your service repository remote address `git remote add origin _your_service_repository_address__`
- change the `server.port` to new port number in `application.properties`
- Congrats you have your new service with all core functionalities -- _**Build Awesome Services**_