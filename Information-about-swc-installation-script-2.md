Welcome to the swc-setup-installation-test wiki!

This page provides some information about the code structure of the second script, so that you can understand the basic workflow.

So basically, the dependencies are divided into various classes with a hierarchy in them. Following figure describes the class hierarchy: 

|swc_installation_test_2_py.Dependency  
|---swc_installation_test_2_py.CommandDependency  
|------swc_installation_test_2_py.EasyInstallDependency  
|------swc_installation_test_2_py.MakeDependency  
|------swc_installation_test_2_py.VersionPlistCommandDependency  
|---swc_installation_test_2_py.PythonDependency  
|---swc_installation_test_2_py.PythonPackageDependency  
|------swc_installation_test_2_py.MercurialPythonPackage  
|------swc_installation_test_2_py.SQLitePythonPackage   
|------swc_installation_test_2_py.TornadoPythonPackage    
|---swc_installation_test_2_py.UserTaskDependency   
|-------swc_installation_test_2_py.EditorTaskDependency  
|---swc_installation_test_2_py.VirtualDependency   

You can refer to the code to see which packages come under which type of dependencies.

CHECKER dictionary stores information about all the dependencies, and CHECKS stores list of the dependencies which are to be checked in current workshop.

The function that performs all the checks is the check() function, which is called from main. If there is some failure, the functions print_system_info() and print_suggestions() are called from the main after the check function.
