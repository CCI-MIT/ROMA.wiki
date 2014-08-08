This site reflects common pitfalls and solutions. For other common pitfalls please refer to the [XColab Common Pitfalls](/CCI-MIT/XCoLab/wiki/Common-Pitfalls) site.
***

**Vensim Models do not work and the log shows `java.lang.UnsatisfiedLinkError: no vendll32 in java.library.path`.** 

If you are running on a linux system verify that your tomcat instance is run with the `JAVA_OPTS` specified in the setup guide pointing to the vensimdll folder. If you are on a Windows/Mac the vensimdlls might be compiled for the wrong architecture and you may therefore not be able to use Vensim locally.