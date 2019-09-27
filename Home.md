Welcome to the TypeCobolBuild wiki!

TypeCobolBuild is the TypeCobol build currently based on RTC [(Rational Team Concert)] (https://jazz.net/downloads/rational-team-concert/releases/5.0.2). The project aims to provide a tool for compiling projects using the parser/generator [TypeCobol](https://github.com/TypeCobolTeam/TypeCobol). 

The TypeCobolBuild project consists of:

- **JTCB** the main java project, it uses the [RTC-SDK](https://jazz.net/downloads/rational-team-concert/releases/5.0.2) (Rational Team Concert) to access files located on RTC Streams.
- **TCB** a DLL (Dynamic Link Library) written using [C++/CLI](https://en.wikipedia.org/wiki/C%2B%2B/CLI) programming language which implements the interoperability between the Java SDK and the .Net Framewok.
- **TypeCobolBuilder** the Build Engine implementation directly in relation with [TypeCobol](https://github.com/TypeCobolTeam/TypeCobol) infrastructure and written using [C#](https://fr.wikipedia.org/wiki/C_sharp) programming language.

### Getting Started

**Download**

The TypeCobolBuild project is available as a [zip download](https://github.com/TypeCobolTeam/TypeCobolBuild/archive/master.zip) or via git:

<pre>
git clone https://github.com/TypeCobolTeam/TypeCobolBuild.git
</pre>

### Prerequisites

You will also need the following prerequisites:

**RTC Plain Java Librairies**
- Download the RTC SDK [RTC-Client-plainJavaLib-5.0.2](https://jazz.net/downloads/rational-team-concert/releases/5.0.2?p=allDownloads).
- Unzip the content of the RTC-Client-plainJavaLib-5.0.2.zip file somewhere, and copy all files of the resulting directory RTC-Client-plainJavaLib-5.0.2 in your local clone repository exactly in the directory TypeCobolBuild/JTCB/rtc_libs. The result should looks like the following screenshot.

![](https://raw.githubusercontent.com/wiki/TypeCobolTeam/TypeCobolBuild/images/rtc_libs.png)

**Rational Team Concert SDK 5.0.2**
- Download the zip file [RTC-SDK-5.0.2.zip] (https://jazz.net/downloads/rational-team-concert/releases/5.0.2/RTC-SDK-5.0.2.zip)
- Unzip the content of the RTC-SDK-5.0.2.zip file somewhere, and copy the file **com.ibm.team.build.toolkit_3.0.1100.v20140903_0652.jar** in your local clone repository exactly in the directory TypeCobolBuild/JTCB/rtc_libs.

**JDK 1.7**
- Download and install the Java [JDK 1.7](http://www.oracle.com/technetwork/java/javase/overview/index.html) or later.
- Set your environment variable JAVA_HOME to the JDK install directory (_for example: set JAVA_HOME=C:\Program Files (x86)\Java\jdk1.7.0_80_).

**Maven**
- The project JTCB is buildable using Maven. We use [Maven (version 3.3.9)](https://maven.apache.org/)
- Add in in your **Path** environment variable the Maven binary directory (_example: C:\Program Files\apache-maven-3.3.9\bin_).

**Gradle**
- The project JTCB is buildable using Gradle. We use [Gradle (version 2.14)](https://gradle.org/)
- Add in in your **Path** environment variable the Gradle binary directory (_example: C:\Program Files\gradle-2.14\bin_).

### Building JTCB
JTCB can be build using [Maven](https://maven.apache.org/) or [Gradle](https://gradle.org/).

**Building with Maven**

The main prerequisite with building using Maven is to store RTC Plain Java Libraries in the Maven local repository on your machine. So the first time that you build the project you must execute the following command in the JTCB directory.

_* TypeCobolBuild\JTCB\RepoRTC.bat_

You use the following Maven commands to respectively: compile, produce a full jar package and produce a full jar package without running tests.

* mvn compile
* mvn package
* mvn package -DskipTests

**Building with Gradle**

With Gradle there is no prerequisite, it is possible to simply specify a directory of custom RTC jar libraries to includes in the project.
So in th JTCB directory you use the following Gradle commands to respectively: compile, compile without tests, produce a full jar package.

* gradle build
* gradle build -x test
* gradle dist

### Building TCB and TypeCobolBuilder

Both TCB and TypeCobolBuilder are build into one VisualStudio 2015 Solution _TypeCobolBuilder.sln_ located in the directory _TypeCobolBuild\TypeCobolBuilder_ of your local clone directory.
The solution target various configurations(Release, Debug), various platforms(x86/Win32 and x64) and various Tools (Maven, Gradle). 
So it is recommanded to build all configurations for all Platforms, as JTCB will match the best Platform for the JDK installed on your machine and the build tool of your choice.

![](https://raw.githubusercontent.com/wiki/TypeCobolTeam/TypeCobolBuild/images/vs_tcb_solutions.png)

**TypeCobol prerequisites and dependencies**

For building the TypeCobolBuilder solution, you will need to pick up from your TypeCobol distribution two assemblies: [**_TypeCobol.exe_**](https://github.com/TypeCobolTeam/TypeCobol) and [**_TypeCobol.Grammar.dll_**](https://github.com/TypeCobolTeam/TypeCobol), both must be put in the directory _TypeCobolBuild/TypeCobolBuilder/packages/TypeCobol_ of your local clone repository, like shown in the screenshot below.

![](https://raw.githubusercontent.com/wiki/TypeCobolTeam/TypeCobolBuild/images/tc_dependencies.png)

### Building a distribution

For building a distribution, the following stages must be followed.
1. Build the entire TypeCobolBuilder solution

2. Goto to the directory  _TypeCobolBuild\JTCB_

3. Run the DOS batch command file Build.bat depending of the the build tool of your choice (Maven or Gradle) execute the following command line.

**  Build maven

**  Build gradle

4. This steps above will create a _dist_ directory which contains a JTCB.jar file with a TCB directory.

### Running JTCB

1. First JTCB needs a connection to a RTC repository.

2. To execute JTCB for generating a COBOL file from a TypeCobol use the following command line.

* java -jar JTCB.jar -i=_type_cobol_input_file_ -o=_cobol_output_file_ -r _rtc_url_repository_ -t _rtc_target_stream_name_ -C _rtc_source_component_name_ -s _rtc_source_workspace_or_stream_name_

**with:**

_type_cobol_input_file_ : full path of the TypeCobol input file

_cobol_output_file_ : the full path of the Cobol output file

_cobol_output_file_ : An RTC URL repository (like : _https://hub.jazz.net/ccm30_)

_rtc_target_stream_name_ : The name of a target RTC Stream in the RTC repository

_rtc_source_component_name_ : The name of Component if the source RTC Workspace or Stream

_rtc_source_workspace_or_stream_name_ : The name of the source RTC Workspace or Stream.


