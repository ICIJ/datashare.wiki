![Datashare: Better analyze information, in all its forms](https://i.imgur.com/0QhxqQo.png)

<p align="center">
<a href="https://datashare-demo.icij.org">Demo</a> |
<a href="https://datashare.icij.org">Download</a> |
<a href="https://icij.gitbook.io/datashare/">User Guide</a> |
<a href="https://github.com/ICIJ/datashare/wiki/Datashare-API">API</a>
</p>

1. [What is Datashare ?](#what-is-datashare)
2. [Who uses it ?](#who-uses-it)
3. [Where can I ask for help ?](#where-can-i-ask-for-help)
4. [Where can I see it in action ?](#where-can-i-see-it-in-action)
5. [Can I run it on my server ?](#can-i-run-it-on-my-server)
6. [Can I customize Datashare ?](#can-i-customize-datashare)

## What is Datashare ?

Welcome to Datashare - a self-hosted documents search software. It is a free and open-source software developed by the [International Consortium of Investigative Journalists](https://www.icij.org) (ICIJ). Initially created to combine multiple [named-entity recognition](https://en.wikipedia.org/wiki/Named-entity_recognition) pipelines, this tool is now a fully-featured search interface to dig into your documents. With the help of several open source tools ([Extract](https://github.com/icij/extract), Apache Tika, Apache Tesseract, CoreNLP, OpenNLP, Elasticsearch, etc), Datashare can be used on one single personal computer as well as on 100 interconnected servers.

## Who uses it ?

Datashare is developed by the ICIJ, a collective of investigative journalists. Datashare is built at the top of technologies and methods already tested with investigations like the [Panama Papers](https://www.icij.org/investigations/panama-papers) or the [Luanda Leaks](https://www.icij.org/investigations/luanda-leaks/). Seeing the growing interest for ICIJ's technology, we decided to open source this key component of our investigations so a single journalist as well as big media organizations could use it on their own documents.

Curious to know more about how we use Datashare ?

* [How ICIJ will rock its tech in 2020](https://www.icij.org/blog/2020/01/how-icij-will-rock-its-tech-in-2020/)
* [How ICIJ analysed 715,000 Luanda Leaks records](https://www.icij.org/investigations/luanda-leaks/how-we-mined-more-than-715000-luanda-leaks-records/)
* [Help test and improve our latest journalism tool](https://www.icij.org/blog/2019/02/datashare-help-test-and-improve-our-latest-journalism-tool/)
* [How Datashare project will help journalists breach borders](https://www.icij.org/blog/2018/05/icijs-datashare-project-will-help-journalists-breach-borders/)

## Where can I ask for help ?

Datashare's [User Guide](https://icij.gitbook.io/datashare/) and [FAQ](https://icij.gitbook.io/datashare/faq/table-of-contents) are published on Gitbook. Please refer to the [Support](https://github.com/ICIJ/datashare/wiki/Datashare-Support) page to report any problem about Datashare. If you're used to Github, you can also [report an issue](https://github.com/ICIJ/datashare/issues) to get in touch quickly with our team.

## Where can I see it in action ?

We setup a [Demo instance of Datashare](https://datashare-demo.icij.org) with a small set of documents from the [Luxleaks](https://www.icij.org/investigations/luxembourg-leaks/) investigation (2014). When using this instance, you will be assigned a temporary user which can star, tag and explore documents.

## Can I run it on my server ?

Datashare was also built to run on a server. This is how we use it for our collaborative projects. Our team is currently working on a proper documentation to help you setup Datashare on your own server. In the meantime, you can have a look at [our installer for Linux](https://github.com/ICIJ/datashare-installer/blob/master/linux/datashare.sh) which uses Docker Compose to create all the resources needed to run a Datashare instance.

## Can I customize Datashare ?

When building Datashare, one of our strategic decisions was to use Elasticsearch to create an index of documents. It would be fair to describe Datashare as a nice looking web interface for Elasticsearch. We want our search platform to be user-friendly while keeping all the powerful Elasticsearch features available for advanced users. This way we ensure that Datashare is usable by non tech-savvy reporters, but still robust enough to satisfy data analysts and developers who want to query the index directly [with our API](https://github.com/ICIJ/datashare/wiki/Datashare-API).

We implemented the possibility to create plugins, to make this process more accessible. Instead of modifying Datashare directly, you could isolate your code with a specific set of features and then configure Datashare to use it. Each Datashare user could pick the plugins they need or want, and have a fully customized installation of our search platform. Please have a look at the [documentation](https://github.com/ICIJ/datashare/wiki/Datashare-Plugins).

