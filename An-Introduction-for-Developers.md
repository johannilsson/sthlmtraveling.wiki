The app consist of two parts. The app (obvious) and a backend service. The app is open sourced but the backend is not. The main reason for this is because it's using API:s provided by SL (Stockholm Public Transport) that is not allowed to be used without a contract with SL. The backend also groups some API calls deals with caching and adds some functionality that is currently missing in the provided API:s.

To be able to contribute and or to compile and run the code your self you need to obtain a API key. To do this simple send an email to sthlmtraveling@markupartist.com. 

To compile the code a class named ApiConf needs to be created in the package com.markupartist.sthlmtraveling.provider. The boilerplate for this class is as follows;

```package com.markupartist.sthlmtraveling.provider;
   public class ApiConf {
      public static String KEY = "YOUR API KEY";
      public static String get(String s) {
          return s;
      }
     public static String apiEndpoint() {
        return "PATH TO ENDPOINT";
     }
  }
```

