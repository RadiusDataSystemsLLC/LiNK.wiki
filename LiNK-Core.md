<img width="300" alt="LiNK" src="http://radiusdatasystems.com/assets/img/technology/linkcorenopadding.png">
<h2><strong>LiNK Core</strong> by Radius Data Systems, LLC</h2>
<strong>LiNK</strong> Core contains common tools for everyday and complex tasks generalized to promote reuse and interoperability.
<br/><br/>
<strong>LiNK</strong> is compositionally designed to facilitate both simple and complex solutions without requiring the overhead of an entire framework. 
<h2>Design Considerations</h2>
<strong>LiNK</strong> Core was designed with the following considerations:
<br/><br/>
<ul>
<li>Compositional design
<ul>
      <li>Any object in <strong>LiNK</strong> Core can be used separately. No need to swallow additional overhead when you just wish to execute a simple process. This allows for a buffet-style "use only what you need" performance model without initializing or paying for in resources what you don’t.</li>
</ul>
</li>
<li>Common functionality
<ul>
      <li><strong>LiNK</strong> Core was designed to encapsulate and abstract common functionality that we, as developers, find ourselves designing over and over again. With <strong>LiNK</strong> Core it’s simple – design once, use as needed, saving time and money.</li>
</ul>
</li>
<li>Customization
<ul>
      <li>We all have run across the need for minor or major customizations and the last thing we need is another inflexible library. While the compositional nature of <strong>LiNK</strong> Core takes care of a lot of these scenarios, we recognized that there may be some components that don’t exactly fit a one-size-fits-all model.  In those scenarios, we’ve planned for some "common use" scenarios but have also provided customization interfaces that allows for modules to be introduced to extend the functionality of <strong>LiNK</strong> Core components without modifying <strong>LiNK</strong> Core’s logic. </li>
	  <li>In these scenarios, all the user would have to do is create a module that implements that custom interface, generate a verification signature from the assembly post-compile, and it’s off to the races.</li>
</ul>
</li>
<li>Cross-Platform support
<ul>
      <li><strong>LiNK</strong> Core was designed on the .NET Standard 2.0 specification. Specifically, all components and functionality support Windows, Centos, and Ubuntu unless otherwise noted. Note: Library may also function on MacOS, Red Hat Linux, and other Linux distributions but those are all that we test on a regular basis.</li>
</ul>
</li>
<li>XML and JSON support
<ul>
      <li>Both XML and JSON are supported. All communication contracts and serializable data structures are required to support both XML and JSON for improved interoperability with other languages and technologies.</li>
</ul>
</li>
<li>Commenting Structure
<ul>
      <li>The source code of <strong>LiNK</strong> Core was designed to be easy to read in itself. However, it’s expected that someone who doesn’t know C# or JAVA can easily read the comments and discern operating structure. All that’s required is an understanding of object oriented fundamentals.</li>
</ul>
</li>
<li>Doesn’t require a certain database technology or schema
<ul>
      <li>While <strong>LiNK</strong> Core has support for several different kinds of RDMS, document, and distributed databases it doesn’t require one to function.</li>
</ul>
</li>
<li>No UI or service layer required
<ul>
      <li>While there is a UI framework (<strong>LiNK</strong> UI) and a service layer (<strong>LiNK</strong> Simple Services) available, <strong>LiNK</strong> Core doesn’t require a UI or even a service layer to operate it. How you use it, is up to you.</li>
</ul>
</li>
</ul>