# Getting Started

## Checklist

1. Reference dependencies or download jars
2. Hook up the server
3. Hook up the client

## Project Setup

The easiest way to use SimEthereal is with a build system that supports
maven-style repositories.  Gradle is my personal favorite.  In that case,
one need only include the SimEthereal dependency.

Gradle:
```
compile "com.simsilica:sim-ethereal:1.1.1"
```

Maven:
```
<dependency> 
  <groupId>com.simsilica</groupId> 
  <artifactId>sim-ethereal</artifactId> 
  <version>1.1.1</version> 
  <type>pom</type> 
</dependency>
```

For direct IDE setup as in the JME SDK, you will need the SimEthereal jars
as well as the related dependencies.

Download the latest release of SimEthereal from:
https://github.com/Simsilica/SimEthereal/releases

Dependencies:
* JME Networking: should already be a library in your SDK.
* SimMath: https://github.com/Simsilica/SimMath/releases
* slf4j: http://www.slf4j.org/download.html  From which you will need at least the API jar.  

## Basic Usage

### Setup Server

### Setup Client

## What Next?

A good place to start would be the more extensive [Documentation](Documentation) page.

Also be sure to check out the case study example at [Example](Example).

And check the background reading at [Resources](Resources).

