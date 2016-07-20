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

