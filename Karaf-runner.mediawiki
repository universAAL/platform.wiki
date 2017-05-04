= How to run universAAL with Apache Karaf =
This section describes how to use Apache Karaf with universAAL by using the Lighting Example. You can consider this tutorial as the starting point to run your own application.

At the end of this tutorial the reader will be able to:
* run the universAAL middleware with Karaf
* install a simple universAAL application, namely the Lighting Example
* configure 2 nodes running the Lighting example, both the client and server side

Please note that we also support other way to run universAAL, refer to [[RD-Container|this]] page for more information.


== Introduction ==
[http://karaf.apache.org/| Apache Karaf] is an implementation of OSGi based on Felix, in particular Karaf extends Felix with some extra features.

We recommend to use our pre-configured Karaf distribution for the universAAL project (namely the universAAL release). You can find [http://universaal.aaloa.org/| here] the universAAL releases available up to now.

In the following, we will refer to the universAAL release 3.2.0 as the most recent one (at the time this page was written), check the [https://github.com/universAAL/platform/wiki/RD-Release-History latest universAAL realase version] before you proceed.
Below a list of useful links with extra documentation you might find interesting:
* [[RD Instructions Release|How to prepare and run the universAAL release]]
* [[RD Middleware|universAAL middleware configurations]]

== Pre-requisites and background knowledge==  

The universAAL release requires:
* Java 1.6, please configure also the JAVA_HOME environment variable
 export JAVA_HOME=<PATH TO YOUR JAVA command, eg. usr/java/jdk1.5.0_07/bin/java>
'''PLEASE NOTE:''' Java 8 is not supported by Karaf 2.x.y, hence the universAAL release might not work properly. Java 8 is supported by Karaf 3.0.0+, so select the appropriate version accordingly.

* [http://karaf.apache.org/index/community/download/archives.html#Karaf2.2.9| Apache Karaf 2.2.9]

The reader should have some basic knowledge of:
* OSGi and Apache Karaf, we suggest to read the [http://karaf.apache.org/manual/latest/index.html|  Karaf manual] and in particular the [http://karaf.apache.org/manual/latest/users-guide/provisioning.html| Karaf feature mechanism]

== Running the universAAL release ==

The next steps will guide you in running the universAAL release.

* Download the [https://github.com/universAAL/distro.karaf/archive/karaf2.2.9.zip universAAL preconfigured Karaf release]. This link will take you to the latest stable version of universAAL based on karaf 2.2.9 (find other versions [https://github.com/universAAL/distro.karaf here]).

* Unzip the archive in you prefered location, as an example:
 universaal-3.2.0-on-karaf

* Export the following environment variable to switch off the DEBUG mode of Karaf (if you want to debug Karaf at runtime please do not type the previous command)
 $ export KARAF_DEBUG=off

* Run the Karaf run script according to you OS
  universaal-3.2.0-on-karaf/bin/karaf clean [LINUX]
  universaal-3.2.0-on-karaf/bin/karaf.bat clean [WINDOWS]
'''NB:''' the ''clean'' argument, is a switch that tells karaf to clean the cache and any previous data of this instance. You may not need it if you don't need to change bundles or if you don't want to wipe the data (e.g: in production).

* At this time, you should see the Karaf prompt command:
  
                                                   ':oxxd:                     
                                              .,cdkOkxdxkO,                    
                                          .;oxdc;'.      c.                    
                                       'cdo;.                                  
                                    'cc;.                                      
                                 .::'                                          
                              .''.                                             
                          .::ol                     'dxd.          ;xxxxxd.    
                       .l0K0NMMx                 .:0WMMMX'        ;WMMMMM:     
  'xkkl     :o      'oxo:kWMMMMM0.           .:oo;dMMMMMMWl      ;WMMMMMo      
 ,NMMK.    oN'   ;dxl.    dMMMMMMX;       .ckx;    ,KMMMMMMx    .NMMMMMo       
 0MMW'   .xK'.:kWKc;;;;;,  cWMMMMMMo   'o0XOc;;;;;. .0MMMMMMX'  ,MMMMMWl;;;;;;'
 ,oddolllc' ;oxxxxxxxxxxc   .dxxxxxx::kxcldddddxxd.   ldxxxxdo   'lddxxxxxxxxd,
                                .,cdo;.                                        
                    l.   ..';coxd:'                                            
                   .kOOkOOkdl;.                                                
                    'odoc,.                                                    
  universAAL Runtime Platform
 Hit '<tab>' for a list of available commands
 and '[cmd] --help' for help on a specific command.
 Hit '<ctrl-d>' or 'osgi:shutdown' to shutdown Karaf.
 karaf@uAAL>


So far so good! You just runned successfully the universAAL release, however you did not start yet the universAAL platform and, later, the Lighting example.

First of all let's install the universAAL platform on Karaf.

Type the following command:
 features:list
This command will show the list of all features, including universAAL features, ready to be installed (actual version numbers may change):
 karaf@uAAL>features:list
 State         Version           Name                                            Repository                              Description
 [uninstalled] [3.2.0          ] uAAL-RI.RAPI                                    universAAL- RemoteInteroperability Remote API.
 [uninstalled] [3.2.0          ] uAAL-RI.Gateway.Multitenant                     universAAL- RemoteInteroperability AALSpace to AALSpace multitenant communicator.
 [uninstalled] [3.2.0          ] uAAL-RI.Service.Gateway                         universAAL-RemoteInteroperability AALSpace to/from web services.
 [uninstalled] [0.3.1          ] transaction                                     karaf-enterprise- 2.2.9            OSGi Transaction Manager
 [uninstalled] [0.3            ] jpa                                             karaf-enterprise- 2.2.9            OSGi Persistence Container
 [uninstalled] [0.3            ] jndi                                            karaf-enterprise- 2.2.9            OSGi Service Registry JNDI access
 [uninstalled] [0.3            ] application-without-isolation                   karaf-enterprise- 2.2.9            Provide EBA archive support
 [uninstalled] [3.2.0          ] uAAL-MW                                         universAAL-3.2.0                   The universAAL runtime based on the Middleware 2.0
 ...

The list of features is pretty long, but don't worry it is not necessary to understand all the available features. 

You just need to understand the most important feature, namely '''uAAL-MW''' the universAAL middleware (actual version numbers may change):
 [uninstalled] [3.2.0          ] uAAL-MW                                         universAAL-3.2.0                   The universAAL runtime based on the Middleware 2.0

The previous line shows that the the uAAL-MW feature is available and '''not''' installed. You need to install it before running other applications (like for example the Lighting example), to do this enter the following command:
 features:install uAAL-MW
Note the results should look like this:
 karaf@uAAL>features:install uAAL-MW

 -------------------------------------------------------------------
 GMS: address=89d9d2b2-ce62-4123-bb60-d4a5a11f1d54, cluster=mw.modules.aalspace.osgi8888, physical  address=X.X.X.X:36056
 -------------------------------------------------------------------
 -------------------------------------------------------------------
 GMS: address=89d9d2b2-ce62-4123-bb60-d4a5a11f1d54, cluster=mw.bus.ui.osgi8888, physical  address=X.X.X.X:40585 
 -------------------------------------------------------------------
 -------------------------------------------------------------------
 GMS: address=89d9d2b2-ce62-4123-bb60-d4a5a11f1d54, cluster=mw.brokers.control.osgi8888, physical  address=X.X.X.X:58284
 -------------------------------------------------------------------
 -------------------------------------------------------------------
 GMS: address=89d9d2b2-ce62-4123-bb60-d4a5a11f1d54, cluster=mw.bus.context.osgi8888, physical  address=X.X.X.X:33388
 -------------------------------------------------------------------
 -------------------------------------------------------------------
 GMS: address=89d9d2b2-ce62-4123-bb60-d4a5a11f1d54, cluster=mw.bus.service.osgi8888, physical address=X.X.X.X:42883
 -------------------------------------------------------------------
 karaf@uAAL>
 
To check the feature is installed, you may list the features again:
 karaf@uAAL>features:list
 State         Version           Name                                            Repository                         Description
 [installed  ] [3.2.0          ] uAAL-MW                                         universAAL-3.2.0                    The universAAL runtime based on the Middleware 2.0

Alternatively, the command to list all installed bundles may be used:
 list
which will output something like (actual versions, and IDs, might change):
 karaf@uAAL>list
 START LEVEL 100 , List Threshold: 50
    ID   State         Blueprint      Level  Name
 [  42] [Active     ] [            ] [   80] Log Monitor (3.0.0)
 [  51] [Active     ] [            ] [   50] wrap_mvn_org.bouncycastle_jce.jdk13_144 (0)
 [  52] [Active     ] [            ] [   50] universAAL Thirdparty jslp library (OSGi) (3.2.0)
 [  53] [Active     ] [            ] [   50] JGroups (3.4.0.Final)
 [  54] [Active     ] [            ] [   50] Gson (2.2.4)
 [  55] [Active     ] [            ] [   50] OSGi R4 Core Bundle (4.1)
 [  56] [Active     ] [            ] [   50] OSGi R4 Compendium Bundle (4.1.0)
 [  57] [Active     ] [            ] [   50] universAAL Middleware XSD Schemas (3.2.0)
 [  58] [Active     ] [            ] [   50] universAAL Middleware Container Interfaces (OSGi) (3.2.0)
 [  59] [Active     ] [            ] [   50] universAAL Middleware Interfaces (OSGi) (3.2.0)
 [  60] [Active     ] [            ] [   50] universAAL Middleware Connector API (OSGi) (3.2.0)
 [  61] [Active     ] [            ] [   50] universAAL Middleware Manager API (OSGi) (3.2.0)
 [  62] [Active     ] [            ] [   50] universAAL Middleware Module API (OSGi) (3.2.0)
 [  63] [Active     ] [            ] [   50] universAAL Middleware Broker API (OSGi) (3.2.0)
 [  64] [Active     ] [            ] [   50] Commons Lang (2.6) 
 [  65] [Active     ] [            ] [   51] universAAL Middleware OSGi Container (3.2.0)
 [  66] [Active     ] [            ] [   52] universAAL Middleware Connector Communication JGroups (OSGi) (3.2.0)
 [  67] [Active     ] [            ] [   52] universAAL Middleware Connector Discovery SLP (OSGi) (3.2.0)
 [  68] [Active     ] [            ] [   52] universAAL Middleware Deploy Connector Karaf (OSGi) (3.2.0)
 [  69] [Active     ] [            ] [   53] universAAL Middleware Module Communication (OSGi) (3.2.0)
 [  70] [Active     ] [            ] [   54] universAAL Middleware Module AALSpace (OSGi) (3.2.0)
 [  71] [Active     ] [            ] [   55] universAAL Middleware Broker Control (OSGi) (3.2.0)
 [  72] [Active     ] [            ] [   56] universAAL Middleware Manager AALSpace (OSGi) (3.2.0)
 [  73] [Active     ] [            ] [   57] universAAL Middleware Manager Deploy (OSGi) (3.2.0)
 [  74] [Active     ] [            ] [   57] universAAL Middleware Configuration Manager OSGi (3.2.0)
 [  75] [Active     ] [            ] [   57] universAAL Middleware Manager Tenant (OSGi) (3.2.0)
 [  76] [Active     ] [            ] [   52] universAAL Middleware Data Representation (OSGi) (3.2.0)
 [  77] [Active     ] [            ] [   53] universAAL Middleware RDF Turtle serializer (OSGi) (3.2.0)
 [  78] [Active     ] [            ] [   59] universAAL Middleware Bus Model (OSGi) (3.2.0)
 [  79] [Active     ] [            ] [   59] universAAL Middleware Context Bus (OSGi) (3.2.0)
 [  80] [Active     ] [            ] [   59] universAAL Middleware Service Bus (OSGi) (3.2.0)
 [  81] [Active     ] [            ] [   59] universAAL Middleware User Interaction Bus (OSGi) (3.2.0)
 [  82] [Active     ] [Created     ] [   59] universAAL Middleware Karaf Shell (3.2.0)
 [  83] [Active     ] [            ] [   60] universAAL Middleware BusMember Tracker (OSGi) (3.2.0)

Some explanations:
* by installing a Karaf feature, you are provisioning your Karaf installation with all the OSGi bundles associated with the feature it-self. In our case, you just downloaded dozen of OSGi bundles from the universAAL repositories and you installed them in the right order.

* you are running the universAAL middleware, hence you've started a new node configured by default as COORDINATOR for the default [https://github.com/universAAL/middleware/wiki/Design-Decisions-from-Consolidation#uSpaces| AAL Space]

* your COORDINATOR created some communication channels, each of them is listening on a specific IP (X.X.X.X) and port (ex. 42883):
  -------------------------------------------------------------------
 GMS: address=89d9d2b2-ce62-4123-bb60-d4a5a11f1d54, cluster=mw.bus.service.osgi8888, physical  address=X.X.X.X:42883
 -------------------------------------------------------------------
* you can type the following command to see the properties of the default AAL Space:
 karaf@uAAL>universaal:spaces 
 Found: 1 AAL Spaces
 ----------------------------------------
 * myHome3 - Super Domestic Home - 8888 - 89d9d2b2-ce62-4123-bb60-d4a5a11f1d54 - mw.modules.aalspace.osgi - http://aaloa.isti.cnr.it/udp.xml

* you can type the following Karaf command to list the nodes that join to the default AAL Space
 karaf@uAAL>universaal:peers 
 Found: 1 Peer
 ----------------------------------------
 * Peer ID: 89d9d2b2-ce62-4123-bb60-d4a5a11f1d54 - Peer Role: COORDINATOR

* Lastly, you can find [[RD Middleware| here]] some more information on how to configure the universAAL middleware (configure the communication channels, discovery connectors or how to run universAAL without networks)

== Provisioning Applications ==
There are several ways to provision applications, throug one or more bundles, in karaf.

# If the application is listed already in the features (ie: by running the <code>features:list</code> command), you may install it directly by running <code>features:install {feature-name}</code> command.
# If it is not listed in the features you may need to add a feature repository that contains the desired feature. To add a feature repository use the command <code>features:addurl {URL}</code> after which you should be able to install it.
# Default feature repositories are listed in ''etc/org.apache.karaf.features.cfg'' file. You may even select there which features should the container install on boot (by adding the comma separated feature names to the ''featuresBoot'' property).
# If your application is just a bundle you can copy the jar bundle to the ''deploy'' folder. In fact for any file created in this folder, karaf will automatically attempt to install it; if it is a bundle it will start it, if it is a library jar it will wrap it, if it is a feature xml it will install all features described in it.

We recommend using features, see [[Karaf-runner#Preparing_Karaf_feature_for_Hello_World| an example of feature configuration]].

= Running the Lighting example with Karaf =

The Lighting example is a simple application developed to show how to use the universAAL platform. You can find [[RD-Lighting-Example-1| here]] a detailed description of the Lighting example.

It is composed by 2 parts: the client side and the server side, both of them require the universAAL middleware in order to run.

[[https://raw.githubusercontent.com/wiki/universAAL/platform/Screenshot_LightingSample.png|frame|border|center|Figure 3: Run Configuration of the lighting example]]

In particular:
* the server side shows a simple GUI with 4 lamps that can be turned on/off
* the client side shows a simple GUI with some buttons to: retrieve the list of lamps, select one lamp, turn it on/off

We will guide you in installing the Lighting example in 2 different scenarions:
* run the client and server side on the same Karaf instance
* run the client and the server on two distinct Karaf instances

Before running the Lighting example, it is required to start the universAAL release (see [[#Running_the_universAAL_release| previous section]]).

== Running the Lighting Example of one Karaf instance ==

Now we can run the Lighting example, but before you need to add some configurations to the universAAL release. 
In particular:
<!-- This is NOT REQUIRED !!-->
<!-- * append the following 2 variables:
 org.universAAL.middleware.peer.is_coordinator=true
 org.universAAL.middleware.peer.member_of=urn:org.universAAL.aal_space:test_env

at the end of this configuration file
 universaal-3.2.0-on-karaf/etc/system.properties
-->
* configure the karaf feature management so it finds the feature containing the Lighting example (You may need to adjust the version number, replace 3.2.0 with the universAAL version you are running):
 karaf@uAAL>features:addurl mvn:org.universAAL.samples/mw.karaf.feature.lighting-uAAL.osgi/3.2.0/xml/features

* install the Lighting example:

 karaf@uAAL>features:install Lighting-uAAL

Now you downloaded the bundles associated to the Lighting example. Ok, now run '''first''' the Lighting server side and then the Lighting client side:
 start 86
[[https://raw.githubusercontent.com/wiki/universAAL/platform/Server.png|frame|border|center|Lighting Server side]]
 start 87
[[https://raw.githubusercontent.com/wiki/universAAL/platform/Client.png|frame|border|center|Lighting Client side]]

Where 86 and 87 are the IDs of the bundles Lighting Server and Lighting client. You can check that such IDs match with your configuration by typing:
 list

Now you can play with the GUI:
# retrieves the Lamps (click on the client button '''Get Lamps''')
# select one lamp (select one of the four items on the text box)
# switch on/off (click '''ON''' or '''OFF''' buttons)

== Running the Lighting example on 2 Karaf instances ==
Now you want to show you how to configure a more complicated scenario.
The scenario is composed by:
* one node configured as COORDINATOR that creates the default AAL Space
* the COORDINATOR runs the Lighting server side
* one node configured as PEER that discovers and joins (automatically) the default AAL Space
* the PEER runs the Lighting client side

Please note that COORDINATOR and PEER will run on 2 different Karaf instances on the same host, but you can do the same if you run COORDINATOR and PEER on different hosts (on the same network).

[[https://raw.githubusercontent.com/wiki/universAAL/platform/LightingSce.png|frame|border|center|Lighting example on 2 nodes]]

Follow these steps:
* crate 2 universAAL releases named differently, for example
 universaal-3.2.0-on-karaf-C  [COORDINATOR]
 universaal-3.2.0-on-karaf-P  [PEER]

* remove, if it already exists, the data folders (can also be done by adding the "clean" flag uppon starting karaf)
 universaal-3.2.0-on-karaf-C/data
 universaal-3.2.0-on-karaf-P/data

* remove the following files
 universaal-3.2.0-on-karaf-C/etc/mw.managers.aalspace.osgi/peer.ids
 universaal-3.2.0-on-karaf-P/etc/mw.managers.aalspace.osgi/peer.ids

*(optional) switch off the debug mode :
 export KARAF_DEBUG=OFF


Note that the peer.ids file stores the ID of the node, since you are want to run 2 instances you have to remove such file in order to let the instance create a random ID (if peer.ids exists the instance will read it).

* configure the PEER instance by appending the following 2 variables at the end of the file:
 universaal-3.2.0-on-karaf-P/etc/system.properties
 org.universAAL.middleware.peer.is_coordinator=false
 org.universAAL.middleware.peer.member_of=urn:org.universAAL.aal_space:test_env

Note that in both the PEER and COORDINATOR you appended the previous two variable, but the COORDINATOR has 
 org.universAAL.middleware.peer.is_coordinator=true

while the PEER has:
 org.universAAL.middleware.peer.is_coordinator=false

This is a sort of constraint of the Lighting example application, your own application will be smarter!

* Run the COORDINATOR
 universaal-3.2.0-on-karaf-C/bin/karaf clean

* Install the universAAL Middleware:
 karaf@uAAL>features:install uAAL-MW

* Check the uSpace and the number of nodes present:
 karaf@uAAL>universaal:spaces
 karaf@uAAL>universaal:peers

* Add and install the Lighting example:
 karaf@uAAL>features:addurl mvn:org.universAAL.samples/mw.karaf.feature.lighting-uAAL.osgi/3.1.1-SNAPSHOT/xml/features
 karaf@uAAL>features:install Lighting-uAAL 

* Run the Lighting Server:
 start 86
 Check the ID of your Lighting Server bundle with the command:
 list

 
Ok, now do the same with the PEER node

* open a new terminal and move to 

 '''universaal-3.2.0-on-karaf-P'''/bin

* Run the PEER
 '''universaal-3.2.0-on-karaf-P'''/bin/karaf clean

* Install the universAAL Middleware:
 karaf@uAAL>features:install uAAL-MW

* Check the uSpace and the number of nodes present:
 karaf@uAAL>universaal:spaces
 karaf@uAAL>universaal:peers

Note that now the result of the command  '''karaf@uAAL>universaal:peers''' (typed from the COORDINATOR or from the PEER consoles) is more interesting:
 karaf@uAAL>universaal:peers 
 Found: 1 Peers
 ----------------------------------------
 Peer ID: 03e4660f-183c-4227-9488-e034e153961c - Peer Role: PEER
 * Peer ID: aba78067-8f5d-4e82-a7d2-80bd205098d5 - Peer Role: COORDINATOR
 The character '''*''' tells you the ID of the instance you are seeing

* Add and install the Lighting example:
 karaf@uAAL>features:addurl mvn:org.universAAL.samples/mw.karaf.feature.lighting-uAAL.osgi/3.1.1-SNAPSHOT/xml/features
 karaf@uAAL>features:install Lighting-uAAL 

* Run the Lighting Client:
 start 87
 Check the ID of your Lighting Client bundle with the command:
 list

Now you should see the Server and Client GUIs and you can play with the commands explained previously:
* '''Get Lamps'''
* Select one lamp and push '''ON''' or '''OFF''' button

The main difference is that you are running an uSpace composed by 2 nodes. One node is the COORDINATOR of the uSpace and it runs the Lighting Server, the other node is a PEER that runs the Lighting Client.

As soon as you invoke '''Get Lamps''' or '''ON/OFF''' buttons, the nodes exchange message over the [[RD-Overview| universAAL busses]]

Refer to [[RD-Middleware#Useful_karaf_features| this page]] to configure the universAAL middleware.

= How to develop with Karaf =

This section describes how to prepare a Karaf feature containing your own application based on universAAL middleware.

As you know, we love using universAAL with Karaf. In Karaf you can use the feature mechanism for installing and uninstalling set of OSGi bundles in one shot.

We recommend to read carefully the  [http://karaf.apache.org/manual/latest/users-guide/provisioning.html| Karaf feature page] before continuing.

This tutorial assume you developed you first universAAL application named [[RD-Hello-World| Hello World!]].

This tutorial tells you how to implement a simple universAAL application by means of the AAL Studio, and it tells you also how to run it with Eclipse.
You can read only the first part and follow this tutorial to learn how to run Hello World! on Karaf instead with Eclipse.

== Preparing Karaf feature for Hello World! ==
Ok, you have developed and tested the Hello World! application, hence you should have the following project in Eclipse

[[https://raw.githubusercontent.com/wiki/universAAL/platform/RD_015.png|frame|border|center|Hello World!]]

We will now see a small example on how to create your own feature. For a longer example [https://github.com/universAAL/applications/wiki/After-development#Testing_your_service_in_universAAL_Karafbased_distribution| see here].

Our goal is to create a Karaf feature that:
* it will install Hello World! on Karaf
* it will check if the universAAL middleware is already installed and, in case, it installs automatically the universAAL middleware

Follow these steps:

* Create a Maven project on the same workspace used for developing Hello World! named:
 myhelloworld.feature.osgi
[[https://raw.githubusercontent.com/wiki/universAAL/platform/MyHelloFeatureOSGI.png|frame|border|center|Hello World!]]

* Add the following empty XML file:
 /myhelloworld.feature.osgi/src/main/features/myhelloWorld-feature.xml

* Now configure the pom.xml file in order to include the XML during the installation process. Use the following template 


Bundle coordinates:
...
 <groupId>org.myuniversaaltraining</groupId>
  <artifactId>myhelloworld.feature.osgi</artifactId>
  <version>1.0.0</version>
  <name>Karaf feature for myHelloWorld application</name>
...

Build section
...
 <build>
    <plugins>
      <plugin>
        <artifactId>maven-resources-plugin</artifactId>
        <executions>
          <execution>
            <id>copy-features</id>
            <phase>generate-resources</phase>
            <goals>
              <goal>copy-resources</goal>
            </goals>
            <configuration>
              <outputDirectory>target/features</outputDirectory>
              <resources>
                <resource>
                  <directory>src/main/features</directory>
                  <filtering>true</filtering>
                </resource>
              </resources>
            </configuration>
          </execution>
        </executions>
      </plugin>
      <plugin>
        <groupId>org.codehaus.mojo</groupId>
        <artifactId>build-helper-maven-plugin</artifactId>
        <executions>
          <execution>
            <id>attach-artifacts</id>
            <phase>package</phase>
            <goals>
              <goal>attach-artifact</goal>
            </goals>
            <configuration>
              <artifacts>
                <artifact>
                  <file>target/features/myhelloWorld-feature.xml</file>
                  <type>xml</type>
                  <classifier>features</classifier>
                </artifact>
              </artifacts>
            </configuration>
          </execution>
        </executions>
      </plugin>
    </plugins>
  </build>
...

The previous configuration tells Maven to include the files in 
 myhelloworld.feature.osgi/src/main/features

to the output directory
 myhelloworld.feature.osgi/target

* Now you can try compiling with Maven the '''myhelloworld.feature.osgi''' project and check the file
 myhelloworld.feature.osgi/target/features/myhelloWorld-feature.xml

* Now you have to prepare your Karaf feature. Edit 
 myhelloworld.feature.osgi/src/main/features/myhelloWorld-feature.xml

By adding the following XML code

 <?xml version="1.0" encoding="UTF-8"?>
 <features xmlns="http://karaf.apache.org/xmlns/features/v1.0.0">

    <feature name="myHelloWorld-feature" description="The Hello World application"
        version="${project.version}" resolver='(obr)'>
        '''<feature>uAAL-MW</feature>'''

        <bundle start-level='91' start='false'>mvn:org.myuniversaaltraining/myhelloworld/1.0.0</bundle>
    </feature>
</features>

The previous code defines the Karaf feature named '''myHelloWorld-feature''' that:
* need '''uAAL-MW''' feature as pre-requisite
* installs the Hello World! application bundle

* Compile and install the Maven project '''myhelloworld.feature.osgi''' 
 mvn install myhelloworld.feature.osgi

* Start the universAAL release 3.2.0
 universaal-3.2.0-on-karaf/bin/karaf clean [LINUX]
 universaal-3.2.0-on-karaf/bin/karaf.bat clean [WINDOWS]

* At this time, you should see the Karaf prompt command:
  
                                                   ':oxxd:                     
                                              .,cdkOkxdxkO,                    
                                          .;oxdc;'.      c.                    
                                       'cdo;.                                  
                                    'cc;.                                      
                                 .::'                                          
                              .''.                                             
                          .::ol                     'dxd.          ;xxxxxd.    
                       .l0K0NMMx                 .:0WMMMX'        ;WMMMMM:     
  'xkkl     :o      'oxo:kWMMMMM0.           .:oo;dMMMMMMWl      ;WMMMMMo      
 ,NMMK.    oN'   ;dxl.    dMMMMMMX;       .ckx;    ,KMMMMMMx    .NMMMMMo       
 0MMW'   .xK'.:kWKc;;;;;,  cWMMMMMMo   'o0XOc;;;;;. .0MMMMMMX'  ,MMMMMWl;;;;;;'
 ,oddolllc' ;oxxxxxxxxxxc   .dxxxxxx::kxcldddddxxd.   ldxxxxdo   'lddxxxxxxxxd,
                                .,cdo;.                                        
                    l.   ..';coxd:'                                            
                   .kOOkOOkdl;.                                                
                    'odoc,.                                                    
  universAAL Runtime Platform
 Hit '<tab>' for a list of available commands
 and '[cmd] --help' for help on a specific command.
 Hit '<ctrl-d>' or 'osgi:shutdown' to shutdown Karaf.
 karaf@uAAL>


* Add the feature and install it
 features:addurl mvn:org.myuniversaaltraining/myhelloworld.feature.osgi/1.0.0/xml/features
 features:install myHelloWorld-feature

Note that the url of a maven feature follows the following rule:
 mvn:<group id of the feature>/<name of the bundle containing the feature>/<version>/xml/features

* After typing the install command, Karaf tries to solve the dependency of '''myHelloWorld-feature''' in particular '''uAAL-MW'''. The universAAL release comes with the '''uAAL-MW''' pre-configured (not installed) hence Karaf knows where to find it:
# Karaf downloads the '''uAAL-MW''' and installs it
# Karaf installs the bundles defined in '''myHelloWorld-feature''' and install it

* Type the command
 list
 ...
 [  83] [Uninstalled  ] [            ] [   91] universAAL Hello World (1.0.0)
 ...

* Type :
 start 83
 karaf@uAAL>start 83
 Hello World!

== How to debug your application with Karaf == 
Of course, you can debug your application. karaf can be started by enabling the remote debug, in particular Karaf will open a socket on a specific port and ip. Eclipse can attach to karaf via socket at runtime.

You need to:
* start the universAAL release in debug mode: you can export the variable
 export KARAF_DEBUG=true

* check the debug option on the script
 universaal-3.2.0-on-karaf/bin/karaf.sh [LINUX]
 universaal-3.2.0-on-karaf/bin/karaf.bat [WIN]

Look for the following properties in the script:
      DEFAULT_JAVA_DEBUG_OPTS="-Xdebug -Xnoagent -Djava.compiler=NONE -Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=5006"

 In the default case, Karaf will listen on port 5006

* Go to Eclipse and create a Debug Configuration  of type '''Remote Java Application'''

[[https://raw.githubusercontent.com/wiki/universAAL/platform/Eclipse.png|frame|border|center|Eclipse Debug Remote]]

* Click on '''Debug'''

* Then put some breakpoint in your code

[[https://raw.githubusercontent.com/wiki/universAAL/platform/Break.png|frame|border|center|Eclipse Debug Remote]]

* Add and install the feature 
 features:addurl mvn:org.myuniversaaltraining/myhelloworld.feature.osgi/1.0.0/xml/features
 features:install myHelloWorld-feature

* Start your application
 start 83

* Eclipse will automatically stop where you put your breakpoint

[[https://raw.githubusercontent.com/wiki/universAAL/platform/Debug2.png|frame|border|center|Eclipse Debug Remote]]
