<img width="300" alt="BlockLiNK" src="http://radiusdatasystems.com/assets/img/technology/blocklinknopadding.png">
<h2><strong>BlockLiNK</strong> by Radius Data Systems, LLC</h2>
Block<strong>LiNK</strong> provides a starting foundation for building blockchain powered solutions. Unlike other blockchain technologies in the field, it's designed with an "integration and utilization first" methodology - providing the ability to quickly build upon existing and popular technologies.
<br/><br/>
It supports building solutions on top of over 20 different blockchain technologies, creating new or using the existing blockchains and networks where applicable for public and private implementations.

<h2>Design Considerations</h2>
Block<strong>LiNK</strong> was built on top of <strong>LiNK</strong> Core and <strong>LiNK</strong> Simple Services, as such it shares many of the design considerations with those portions of the <strong>LiNK</strong> infrastructure.
<br/><br/>
<a href="http://radiusdatasystems.com/assets/img/technology/blocklinkbuilton.png" target="_blank"><img src="http://radiusdatasystems.com/assets/img/technology/blocklinkbuilton.png"></a><br/>
<i>Click image to Enlarge</i>
<br/><br/>
Block<strong>LiNK</strong> was designed with the following considerations:
<br/><br/>
<ul>
<li><strong>Scalability</strong>
<ul>
      <li>Many Blockchain solutions, including some that we’ve integrated with are known to have issues scaling with increased transaction costs. While there isn’t much we can do about the scaling issues of the public networks, Block<strong>LiNK</strong> supports operational segregation and partitioning to multiple blockchains for private and permissioned implementations.</li>
</ul>
</li>
<li><strong>Ease of Integration</strong>
<ul>
      <li>There are many blockchain product and networks out there, but most blockchains share a core-set of fundamentals. While each blockchain technology is slightly different, Block<strong>LiNK</strong> abstracts the differences and provides a simplified way to interact, delegating the specified blockchain to a parameter or configuration setting. </li>
	  <li>By focusing on the fundamentals and abstracting common features that one or more supported blockchain supports, Block<strong>LiNK</strong> allows for focus to shift from specifics to a generalized implementation – removing or lessoning the need for blockchain technology specializations. </li>
</ul>
</li>
<li><strong>Compositional Design</strong>
<ul>
      <li>Any object in Block<strong>LiNK</strong> can be used separately. No need to swallow additional overhead when you just wish to utilize a single utility. This allows for a buffet-style "use only what you need" performance model without initializing or paying for in resources what you don’t. Only need an Ethereum miner or an Ethereum Wallet for use with the public network? Only use that portion of Block<strong>LiNK</strong> without having to initialize the other components.</li>
</ul>
</li>
<li><strong>Freedom of Infrastructure</strong>
<ul>
      <li>Already using Kubernetes or Docker? Want to run the Block<strong>LiNK</strong> on Azure, AWS, or GoogleCloud or on a consumer-level PC or Hardware? No Problem. Infrastructure and Platform-specific APIs aren't used in the Block<strong>LiNK</strong>. This allows for a portable system with a freedom of choice without getting locked into a golden cage or tied to a particular platform or infrastructure.</li>
</ul>
</li>
<li><strong>Cross-Platform Support</strong>
<ul>
      <li>All components of Block<strong>LiNK</strong> were designed on the .NET Standard 2.0 specification. Specifically, all components and functionality support Windows, Centos, and Ubuntu unless otherwise noted. Block<strong>LiNK</strong> may also function on MacOS, Red Hat Linux, and other Linux distributions but those are all that we test on a regular basis.</li>
</ul>
</li>
<li><strong>Commenting Structure</strong>
<ul>
      <li>The source code of Block<strong>LiNK</strong> was designed to be easy to read in itself. However, it's expected that someone who doesn't know C# or JAVA can easily read the comments and discern operating structure. All that's required is an understanding of object-oriented fundamentals.</li>
</ul>
</li>
<li><strong>No UI required</strong>
<ul>
      <li>Block<strong>LiNK</strong> doesn't require a UI to operate, all operations can be invoked via the Command-line or from the assembly/framework directly via call. How you use it, is up to you.</li>
</ul>
</li>
</ul>
<h2>BlockLiNK Non-Immutable, Versioned, Contracts</h2>
Block<strong>LiNK</strong> provides what we call “Non-Immutable, Versioned, Contracts”. These contracts are designed in a Block<strong>LiNK</strong>-specific extended version of JavaScript that allows for the development of processes that can be executed Just-in-time (JIT).
<br/><br/>
These contracts are stored, signed, and versioned as to provide an auditing trail and a layer of security given the JIT nature of operations. These contracts are targeted to private and permissioned blockchain implementations but aren’t restricted to these uses as they could be applicable for use with the public networks as well.
<br/><br/>
These contracts support all Block<strong>LiNK</strong> supported blockchains, even those that do not natively support any notion of smart contracts.
<h2>Features</h2>
Block<strong>LiNK</strong> provides the following features:
<br/><br/>
<a href="http://radiusdatasystems.com/assets/img/technology/blocklinkfeatures.png" target="_blank"><img src="http://radiusdatasystems.com/assets/img/technology/blocklinkfeatures.png"></a><br/>
<i>Click image to Enlarge</i>
<h2>Supported Blockchains</h2>
<a href="https://bitcoin.org" target="_blank">Bitcoin (BTC)</a><br/>
<a href="https://bitcoingold.org" target="_blank">Bitcoin Gold (BTG)</a><br/>
<a href="https://www.bitcoincash.org/" target="_blank">Bitcoin Cash (BCC)</a><br/>
<a href="https://colossusxt.io/" target="_blank">Colossus (COLX)</a><br/>
<a href="https://www.dash.org/" target="_blank">Dash (DASH)</a><br/>
<a href="https://dogecoin.com/" target="_blank">Dogecoin (DOGE)</a><br/>
<a href="https://dystem.io/" target="_blank">Dystem (DTEM)</a><br/>
<a href="https://feathercoin.com/" target="_blank">Feathercoin (FTC)</a><br/>
<a href="https://gincoin.io/" target="_blank">Gincoin (GIN)</a><br/>
<a href="https://www.gobyte.network/" target="_blank">Gobyte (GBX)</a><br/>
<a href="https://www.groestlcoin.org/" target="_blank">Groestlcoin (GRS)</a><br/>
<a href="https://blockstream.com/liquid/" target="_blank">Liquid (LBTC)</a><br/>
<a href="https://litecoin.org/" target="_blank">Litecoin (LTC)</a><br/>
<a href="https://mogwaicoin.org/" target="_blank">Mogwai (MOG)</a><br/>
<a href="https://monacoin.org/" target="_blank">Monacoin (MONA)</a><br/>
<a href="https://monoeci.io/" target="_blank">Monoeci (XMCC)</a><br/>
<a href="https://www.polispay.org/" target="_blank">Polis (POLIS)</a><br/>
<a href="https://ufobject.com/" target="_blank">Uniform Fiscal Object (UFO)</a><br/>
<a href="https://viacoin.org/" target="_blank">Viacoin (VIA)</a><br/>
<a href="https://zclassic.org/" target="_blank">ZClassic (ZCL)</a><br/>
<a href="https://www.jpmorgan.com/country/US/en/Quorum" target="_blank">Quorum</a><br/>
<a href="https://www.ethereum.org/" target="_blank">Ethereum</a><br/>
ERC-20 Token Support