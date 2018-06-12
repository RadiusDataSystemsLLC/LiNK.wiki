<img width="300" height="340" alt="LiNK" src="http://radiusdatasystems.com/assets/img/technology/linkcorenopadding.png">
<h2><strong>LiNK Core</strong> by Radius Data Systems, LLC</h2>
<strong>LiNK</strong> Core contains common tools for everyday and complex tasks generalized to promote reuse and interoperability.
<br/><br/>
<strong>LiNK</strong> is compositionally designed to facilitate both simple and complex solutions without requiring the overhead of an entire framework. 
<h2>Design Considerations</h2>
<strong>LiNK</strong> Core was designed with the following considerations:
<br/><br/>
<ul>
<li><strong>Compositional design</strong>
<ul>
      <li>Any object in <strong>LiNK</strong> Core can be used separately. No need to swallow additional overhead when you just wish to execute a simple process. This allows for a buffet-style "use only what you need" performance model without initializing or paying for in resources what you don’t.</li>
</ul>
</li>
<li><strong>Common functionality</strong>
<ul>
      <li><strong>LiNK</strong> Core was designed to encapsulate and abstract common functionality that we, as developers, find ourselves designing over and over again. With <strong>LiNK</strong> Core it’s simple – design once, use as needed, saving time and money.</li>
</ul>
</li>
<li><strong>Customization</strong>
<ul>
      <li>We all have run across the need for minor or major customizations and the last thing we need is another inflexible library. While the compositional nature of <strong>LiNK</strong> Core takes care of a lot of these scenarios, we recognized that there may be some components that don’t exactly fit a one-size-fits-all model.  In those scenarios, we’ve planned for some "common use" scenarios but have also provided customization interfaces that allows for modules to be introduced to extend the functionality of <strong>LiNK</strong> Core components without modifying <strong>LiNK</strong> Core’s logic. </li>
	  <li>In these scenarios, all the user would have to do is create a module that implements that custom interface, generate a verification signature from the assembly post-compile, and it’s off to the races.</li>
</ul>
</li>
<li><strong>Cross-Platform support</strong>
<ul>
      <li><strong>LiNK</strong> Core was designed on the .NET Standard 2.0 specification. Specifically, all components and functionality support Windows, Centos, and Ubuntu unless otherwise noted. Note: Library may also function on MacOS, Red Hat Linux, and other Linux distributions but those are all that we test on a regular basis.</li>
</ul>
</li>
<li><strong>XML and JSON support</strong>
<ul>
      <li>Both XML and JSON are supported. All communication contracts and serializable data structures are required to support both XML and JSON for improved interoperability with other languages and technologies.</li>
</ul>
</li>
<li><strong>Commenting Structure</strong>
<ul>
      <li>The source code of <strong>LiNK</strong> Core was designed to be easy to read in itself. However, it’s expected that someone who doesn’t know C# or JAVA can easily read the comments and discern operating structure. All that’s required is an understanding of object oriented fundamentals.</li>
</ul>
</li>
<li><strong>Doesn’t require a certain database technology or schema</strong>
<ul>
      <li>While <strong>LiNK</strong> Core has support for several different kinds of RDMS, document, and distributed databases it doesn’t require one to function.</li>
</ul>
</li>
<li><strong>No UI or service layer required</strong>
<ul>
      <li>While there is a UI framework (<strong>LiNK</strong> UI) and a service layer (<strong>LiNK</strong> Simple Services) available, <strong>LiNK</strong> Core doesn’t require a UI or even a service layer to operate it. How you use it, is up to you.</li>
</ul>
</li>
</ul>
<h2>Feature Matrix</h2>
<strong>LiNK</strong> Core is split up into several portions. These portions are the following:
<br/><br/>
<ul>
<li><strong>Utilities</strong>
<ul>
      <li>Utilities contains common functionality for rapid development purposes.</li>
</ul>
</li>
<li><strong>Authentication</strong>
<ul>
      <li>Authentication Token management and other Authentication functionality.</li>
</ul>
</li>
<li><strong>Messaging</strong>
<ul>
      <li>A complete TCP-based messaging framework.</li>
</ul>
</li>
<li><strong>Finance</strong>
<ul>
      <li>Financial transaction gateways and other functionality.</li>
</ul>
</li>
<li><strong>Data Acquisition</strong>
<ul>
      <li>A complete data acquisition framework with optional meta-data driven templating support for acquiring data from various sources including data harvesting from publically available and interactive data sources.</li>
</ul>
</li>
<li><strong>Data Processing</strong>
<ul>
      <li>A modular data processing engine with optional meta-data driven templating support for custom functionality and "chaining" of events during the data life span (i.e. Acquisition -> Identification -> Processing -> Validation -> Delivery).</li>
</ul>
</li>
<li><strong>Data Identification</strong>
<ul>
      <li>An engine designed for identifying data elements in unstructured data using both rules driven and cognitive analysis with optional meta-data driven templating support. Also supports custom functionality and "chaining" of events during the data life span (i.e. Acquisition -> Identification -> Processing -> Validation -> Delivery).</li>
</ul>
</li>
<li><strong>Data Validation</strong>
<ul>
      <li>A complete data validation engine with optional meta-data driven templating support. Also supports custom functionality and "chaining" of events during the data life span (i.e. Acquisition -> Identification -> Processing -> Validation -> Delivery).</li>
</ul>
</li>
</ul>
<h3>Utilities Feature Matrix</h3>
<a href="http://radiusdatasystems.com/assets/img/technology/utilitiesfeaturematrix.png" target="_blank"><img src="http://radiusdatasystems.com/assets/img/technology/utilitiesfeaturematrix.png"></a><br/>
<i>Click image to Enlarge</i>
<h3>Data Feature Matrix</h3>
<a href="http://radiusdatasystems.com/assets/img/technology/datafeaturematrix.png" target="_blank"><img src="http://radiusdatasystems.com/assets/img/technology/datafeaturematrix.png"></a><br/>
<i>Click image to Enlarge</i>
<h3>Authentication, Messaging, and Finance Feature Matrix</h3>
<a href="http://radiusdatasystems.com/assets/img/technology/miscfeaturematrix.png" target="_blank"><img src="http://radiusdatasystems.com/assets/img/technology/miscfeaturematrix.png"></a><br/>
<i>Click image to Enlarge</i>