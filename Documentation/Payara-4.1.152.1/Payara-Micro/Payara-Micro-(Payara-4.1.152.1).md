# Contents
* [1. Overview](#1-overview)
* [2. Documentation Conventions](#2-documentation-conventions)
* [3. Starting an Instance](#3-starting-an-instance)
  * [3.1 Starting an Instance from the Command Line](#31-starting-an-instance-from-the-command-line)
  * [3.2 Starting an Instance Programmatically](#32-starting-an-instance-programmatically)
* [4. Deploying an Application](#4-deploying-an-application)
  * [4.1 Deploying an Application from the Command Line](#41-deploying-an-application-from-the-command-line)
  * [4.2 Deploying an Application Programmatically](#42-deploying-an-application-programmatically)
* [5. Configuring an Instance](#5-configuring-an-instance)
  * [5.1 Configuring an Instance from the Command Line](#51-configuring-an-instance-from-the-command-line)
  * [5.2 Configuring an Instance Programmatically](#52-configuring-an-instance-programmatically)
* [6. Stopping an Instance](#6-stopping-an-instance)
  * [6.1 Stopping an Instance from the Command Line](#61-stopping-an-instance-from-the-command-line)
  * [6.2 Stopping an Instance Programmatically](#62-stopping-an-instance-programmatically)
* [7. Appendices](#7-appendices)
  * [7.1 Payara Micro Command Line Options](#71-payara-micro-command-line-options)

# 1. Overview
This page shall cover how to use Payara Micro 4.1.152.1.  

Payara Micro is an embedded release of Payara built from the Payara Embedded Web release. It allows you to deploy and run WAR files from the command line with a single command, and also features automatic, dynamic clustering with Hazelcast.

# 2. Documentation Conventions
Any commands listed will be written assuming they are being run from the same directory as the Payara Micro JAR file.  

Any commands listed will also be written assuming that the system environment variables have been set up to have Java on the system Path.

# 3. Starting an Instance
This section details the very basics of starting an instance.

## 3.1 Starting an Instance from the Command Line
To start an instance of Payara Micro from the command line, you simply run the JAR:  

    ```java -jar payara-micro.jar```

This single command is all you need to run Payara Micro instances; additional configuration options are all a part of this command.

## 3.2 Starting an Instance Programmatically
You need to import two classes from the fish.payara.micro package (contained in the Payara Micro JAR):  

    ```import fish.payara.micro.BootstrapException;
    import fish.payara.micro.PayaraMicro;```

You can then start an instance by calling the `getInstance()` and `bootstrap()` methods from the PayaraMicro class. 
This initialisation will throw a _BootstrapException_ exception, so you will need to surround it with a try-catch, or have the parent method throw the exception.

A simple example is as follows:

    ```import fish.payara.micro.BootstrapException;
    import fish.payara.micro.PayaraMicro;
    
    public class EmbeddedPayara 
    { 
        public static void main(String[] args) throws BootstrapException
        {   
            PayaraMicro.getInstance().bootStrap();
        }    
    }```
    
# 4. Deploying an Application
This section details how to deploy an application.

## 4.1 Deploying an Application from the Command Line
As noted in [section 3.1](#31-starting-an-instance-from-the-command-line), all Payara Micro actions are run for the Payara Micro JAR, all in one command; it is not possible to start an instance with one command, and deploy an application to it with another.

The general structure of starting and configuring an instance is as follows:

    ```java -jar payara-micro.jar _--option1_ _--option2_ ...```
      
The options available can be seen by running the JAR with the `--help` option, or by consulting the [Payara Micro Command Line Options](#71-payara-micro-command-line-options) section in the [Appendices](#7-appendices).

The option to deploy a WAR file to an instance is the `--deploy` option. 
See below for an example of starting a Payara Micro instance and deploying a WAR file:

    ```java -jar payara-micro.jar --deploy example.war```

## 4.2 Deploying an Application Programmatically
There are two methods you can use to deploy an application: `addDeployment(String pathToWar)`, and `addDeploymentFile(File file)`.

The first, `addDeployment(String pathToWar)`, accepts a String that points to the path of the file to be deployed. For example:

    ```import fish.payara.micro.BootstrapException;
    import fish.payara.micro.PayaraMicro;
    
    public class EmbeddedPayara 
    {
        public static void main(String[] args) throws BootstrapException 
        {
            PayaraMicro.getInstance().addDeployment(/home/user/example.war).bootStrap();
        }
    }```

The second method, `addDeploymentFile(File file)`, functions in the same way as the `addDeployment(String pathToWar)` method, but takes a File object as its parameter instead:

    ```import fish.payara.micro.BootstrapException;
    import fish.payara.micro.PayaraMicro;
    import java.io.File;
    
    public class EmbeddedPayara 
    {
        public static void main(String[] args) throws BootstrapException 
        {
            File file = new File("/home/user/example.war");
            PayaraMicro.getInstance().addDeploymentFile(file).bootStrap();
        }
    }```

Unlike when controlling Payara Micro from the command line, you can split the instance initialisation and configuration across multiple lines methods. For example, to deploy an application on one line, and start the instance on another:

    ```import fish.payara.micro.BootstrapException;
    import fish.payara.micro.PayaraMicro;
    
    public class EmbeddedPayara 
    {
        public static void main(String[] args) throws BootstrapException 
        {
            PayaraMicro micro = PayaraMicro.getInstance();
            micro.addDeployment("/home/user/example.war");
            micro.bootStrap();
        }
    }```

You **cannot**, however, configure an instance any further once it has been started (with the `bootstrap()` method).

# 5. Configuring an Instance
This section details how to configure a Payara Micro instance.

## 5.1 Configuring an Instance from the Command Line

## 5.2 Configuring an Instance Programmatically

# 6. Stopping an Instance

## 6.1 Stopping an Instance from the Command Line

## 6.2 Stopping an Instance Programmatically

# 7. Appendices

## 7.1 Payara Micro Command Line Options