ccanlint is a complex tool, whose main job is to help you write better modules.  It consists of a series of tests, which you can view with "ccanlint -l":

>Compulsory tests:
>   main_header_exists        Module has main header file
>   info_exists               Module has _info file
>   depends_exist             Module's CCAN dependencies can be found
>   objects_build             Module object files can be built
>   module_builds             Module can be built from object files
>   main_header_compiles      Modules main header compiles
>   depends_build             Module's CCAN dependencies can be found or built
>   module_links              Module can be linked against trivial program
>Normal tests:
>   tests_exist               Module has test directory with tests in it
>   tests_helpers_compile     Module test helper objects compile
>   tests_compile             Module tests compile
>   tests_pass                Module's run and api tests pass
>   tests_pass_valgrind       Module's run and api tests succeed under valgrind
>   tests_pass_valgrind_noleaks Module's run and api tests have no memory leaks
>   tests_compile_coverage    Module tests compile with -fprofile-arcs -ftest-coverage
>   tests_coverage            Module's tests cover all the code
>   reduce_features           Produce config.h with reduced features
>   objects_build_with_stringchecks Module compiles with extra ctype.h and str function checks
>   objects_build_without_features Module object files can be built (without features)
>   no_trailing_whitespace    Module's source code has no trailing whitespace
>   license_exists            Module has License: entry in _info, and LICENSE symlink/file
>   license_file_compat       Source files don't contain incompatible licenses
>   license_depends_compat    CCAN dependencies don't contain incompatible licenses
>   license_comment           Source and header files refer to LICENSE
>   info_summary_single_line  Module has a single line summary in _info
>   info_documentation_exists Module has documentation in _info
>   headers_idempotent        Module headers are #ifndef/#define wrapped
>   hash_if                   Features are checked with #if not #ifdef
>   examples_exist            _info and main header file have Example: sections
>   examples_relevant         Example: sections demonstrate appropriate function
>   examples_compile          Module examples compile
>   examples_run              Module examples with expected output give that output
>   depends_build_without_features Module's CCAN dependencies can be found or built (reduced features)
>   tests_helpers_compile_without_features Module tests helpers compile (without features)
>   tests_compile_without_features Module tests compile (without features)
>   tests_pass_without_features Module's run and api tests pass (without features)
>   depends_accurate          Module's CCAN dependencies are the only CCAN files #included
>   avoids_cpp_reserved       Modules main header compiles without C++ reserved words