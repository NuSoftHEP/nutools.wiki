This page will document changes needed when upgrading from art 3.14 to art 3.15.

## deprecated methods

1. `cet::split_path` is deprecated
  - problem: 
```
/scratch/garren/nu/v3_24_00/srcs/nugen/nugen/EventGeneratorBase/GENIE/GENIEHelper.cxx: In member function ‘void evgb::GENIEHelper::ExpandFluxFilePatternsDirect()’:
/scratch/garren/nu/v3_24_00/srcs/nugen/nugen/EventGeneratorBase/GENIE/GENIEHelper.cxx:1974:20: error: ‘void cet::split_path(const std::string&, std::vector<std::__cxx11::basic_string<char> >&)’ is deprecated: use cet::split_search_path() [-Werror=deprecated-declarations]
 1974 |     cet::split_path(fFluxSearchPaths,dirs);
      |     ~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~
In file included from /scratch/garren/nu/v3_24_00/srcs/nugen/nugen/EventGeneratorBase/GENIE/GENIEHelper.cxx:172:
/products/cetlib/v3_19_00/slf7.x86_64.e28.prof/include/cetlib/split_path.h:15:55: note: declared here
   15 |   [[deprecated("use cet::split_search_path()")]] void split_path(
      |                                                       ^~~~~~~~~~
```
  - solution:
```
@@ -169,7 +169,7 @@
 #include "art/Framework/Services/Registry/ServiceHandle.h"
 #include "cetlib/search_path.h"
 #include "cetlib/getenv.h"
-#include "cetlib/split_path.h"
+#include "cetlib/split_search_path.h"
 #include "cetlib_except/exception.h"
 #include "fhiclcpp/ParameterSet.h"
 #include "messagefacility/MessageLogger/MessageLogger.h"
@@ -1971,7 +1971,7 @@ namespace evgb {
     if ( fFluxType.find("tree_") == 0 ) randomizeFiles = true;
 
     std::vector<std::string> dirs;
-    cet::split_path(fFluxSearchPaths,dirs);
+    dirs=cet::split_search_path(fFluxSearchPaths);
     if ( dirs.empty() ) dirs.push_back(std::string()); // at least null string
 
     glob_t g;
```
