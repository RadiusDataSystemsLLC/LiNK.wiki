<img width="300" alt="LiNK" src="http://radiusdatasystems.com/assets/img/technology/linksimpleservicesnopadding.png">
<h2><strong>LiNK Simple Services</strong> by Radius Data Systems, LLC</h2>
<strong>LiNK</strong> Simple Services is a micro-service infrastructure. It consists of simple service bus and host controllers designed with modularity in mind to support all levels of customization.
<br/><br/>
<strong>LiNK</strong> Simple Services also consists of processing modules designed for various enterprise purposes such as integration services and targeted functionality. This includes Natural Language Processing, Image Analytics, Chat bots, and other AI processes. 
<h2>Design Considerations</h2>
<strong>LiNK</strong> Simple Services was designed with the following considerations:
<br/><br/>
<ul>
<li><strong>MicroService oriented design</strong>
<ul>
      <li><strong>LiNK</strong> Simple Services was designed with MicroService and domain driven system design patterns in mind. That doesn’t mean however, that it’s limited to just those types of architectures. The modularity and customization-friendly design make it a powerful but flexible technology that doesn’t limit the project, development, or conceptual choices.</li>
</ul>
</li>
<li><strong>Modularity</strong>
<ul>
      <li><strong>LiNK</strong> Simple Services was designed with modularity in mind. Most features pertaining to common services and networking scenarios are configuration-only. All process and custom logic is delegated to an interface-defined module implementation that allows us to focus on what makes the service unique.</li>
</ul>
</li>
<li><strong>Freedom of Infrastructure</strong>
<ul>
      <li>Already using Kubernetes or Docker? Want the application to run on Azure, AWS, or GoogleCloud? Using Apache, Nginx, or IIS as a web server or reverse proxy? No Problem. Infrastructure and Platform-specific APIs aren’t used in <strong>LiNK</strong> Simple Services. This allows for a portable system with a freedom of choice without getting locked into a golden cage or tied to a particular platform or infrastructure.</li>
</ul>
</li>
<li><strong>Cross-Platform support</strong>
<ul>
      <li>All components of <strong>LiNK</strong> Simple Services were designed on the .NET Standard 2.0 specification with the exception of the Light Service Host Container which was developed on PHP7. Specifically, all components and functionality support Windows, Centos, and Ubuntu unless otherwise noted. <i>Solution may also function on MacOS, Red Hat Linux, and other Linux distributions but those are all that we test on a regular basis.</i></li>
</ul>
</li>
<li><strong>XML and JSON support</strong>
<ul>
      <li>Both XML and JSON are supported. All communication contracts and serializable data structures are required to support both XML and JSON for improved interoperability with other languages and technologies.</li>
</ul>
</li>
<li><strong>Commenting Structure</strong>
<ul>
      <li>The source code of <strong>LiNK</strong> Simple Services was designed to be easy to read in itself. However, it’s expected that someone who doesn’t know C# or JAVA can easily read the comments and discern operating structure. All that’s required is an understanding of object oriented fundamentals.</li>
</ul>
</li>
<li><strong>Doesn’t require a certain database technology or schema</strong>
<ul>
      <li>While <strong>LiNK</strong> Simple Services has support for several different kinds of RDMS, document, and distributed databases it doesn’t require one to function. It can be all configuration-file based if desired.</li>
</ul>
</li>
<li><strong>No UI required</strong>
<ul>
      <li>While there is a UI framework (<strong>LiNK</strong> UI) that may have some cooresponding modules for ease-of-use <strong>LiNK</strong> Simple Services doesn’t require a UI to operate. How you use it, is up to you.</li>
</ul>
</li>
</ul>
<h2>Feature Matrix</h2>
<strong>LiNK</strong> Simple Services is split up into several portions. These portions are the following:
<br/><br/>
<ul>
<li><strong>Web Service Host Container</strong>
<ul>
      <li>Tired of stringing up a web service every time you want to create one? So were we. <strong>LiNK</strong> Simple Services's Web Service Host Containers can be configured to support both RESTFul and SOAP oriented services. XML messaging, JSON messaging, connection and message encryption, and Token-based Authentication fully supported - Leaving one to focus on what truly matters, the service logic.</li>
      <li>All one has to do is create a module that implements the Web Service Host Container interface, generate a verification signature from the assembly post-compile, and deploy it with the Web Service Host Container itself -> the rest is handled automatically.</li>
      <li>A single Web Service Host Container can support any number of web service modules but can also be set up in a singleton/grouped for federation, horizontal scaling, and logical separation purposes.</li>
</ul>
</li>
<li><strong>Service Host Container</strong>
<ul>
      <li>Tired of stringing up a Windows service or Linux deamon every time you want to create one? So were we. <strong>LiNK</strong> Simple Services's Service Host Containers can be deployed on either Windows or Linux and configured with those environments in mind – Leaving one to focus on what truly matters, the service logic.</li>
      <li>All one has to do is create a module that implements the Service Host Container interface, generate a verification signature from the assembly post-compile, and deploy it with the Service Host Container itself -> the rest is handled automatically.</li>
      <li>A single Service Host Container can support any number of service modules but can also be set up in a singleton/grouped for federation, horizontal scaling, and logical separation purposes.</li>
</ul>
</li>
<li><strong>Light Service Host Container</strong>
<ul>
      <li>Sometimes the use of a CLR (common language runtime) or a JVM (Java Virtual Machine) requires a level of overhead in cost and resource consumption that is unreasonable for simple data-exchange or otherwise simplistic services. This is why <strong>LiNK</strong> Simple Services's Light Service Host Container exists. It’s written in PHP7 and is designed to not only simplify and hasten development (in a similar design as that of the other host containers) but is also designed to run on the most basic and standard PHP7 installs with a focus on interoperability.</li>
</ul>
</li>
</ul>
<h2>Available Modules</h2>
<strong>LiNK</strong> Simple Services has several service modules that exist today and are in operation. They are used in the LiNK Distributed Network and other projects.
<br/><br/>
They are pictured below:
<br/><br/>
<a href="http://radiusdatasystems.com/assets/img/technology/availableservicemodules.png" target="_blank"><img src="http://radiusdatasystems.com/assets/img/technology/availableservicemodules.png"></a><br/>
<i>Click image to Enlarge</i>
<h2>Configuration Examples</h2>
<h3>Simple Web Service Host Configuration Example</h3>
<a href="http://radiusdatasystems.com/assets/img/technology/simplewebservicehostexample.png" target="_blank"><img src="http://radiusdatasystems.com/assets/img/technology/simplewebservicehostexample.png"></a><br/>
<i>Click image to Enlarge</i>
<h3>Simple Service Host Configuration Example</h3>
<a href="http://radiusdatasystems.com/assets/img/technology/simpleservicehostexample.png" target="_blank"><img src="http://radiusdatasystems.com/assets/img/technology/simpleservicehostexample.png"></a><br/>
<i>Click image to Enlarge</i>
<h3>System Design Example (Buy, Sell, Exchange, and Risk Assessment concerning digital assets)</h3>
<strong><i>This is an example and not expected to be a functional design.</i></strong> <br/><br/>Architecture is overblown to illistrate the configuration possibility and not meant as a workable solution.
<a href="http://radiusdatasystems.com/assets/img/technology/simplesystemdesignexample.png" target="_blank"><img src="http://radiusdatasystems.com/assets/img/technology/simplesystemdesignexample.png"></a><br/>
<i>Click image to Enlarge</i>