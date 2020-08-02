# atom4R - Tools to read/write/publish metadata as Atom XML format

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.3970170.svg)](https://doi.org/10.5281/zenodo.3970170)

Provides tools to read/write/publish metadata based on the [Atom XML syndication format](https://www.ietf.org/rfc/rfc4287). This includes support of [Dublin Core XML implementation](https://www.dublincore.org/specifications/dublin-core/dc-xml-guidelines/), and a client to APIs implementing the AtomPub SWORD API specification.

***

If you wish to sponsor ``atom4R``, do not hesitate to [contact me](mailto:emmanuel.blondel1@gmail.com)

Many thanks to the following organizations that have provided fundings for strenghtening the ``atom4R`` package:

<div style="float:left;"><a href="http://www.cnrs.fr"><img src="http://www.cnrs.fr/themes/custom/cnrs/logo.svg" height=200 width=200/></a><a href="https://inee.cnrs.fr/fr/zones-ateliers"><img src="https://inee.cnrs.fr/sites/institut_inee/files/inline-images/logo-za_0_0.jpg" height=200 width=400/></a></div>











***

**Table of contents**

[**1. Overview**](#package_overview)<br/>
[**2. Package status**](#package_status)<br/>
[**3. Credits**](#package_credits)<br/>
[**4. User guide**](#user_guide)<br/>
&nbsp;&nbsp;&nbsp;[4.1 Installation](#install_guide)<br/>
&nbsp;&nbsp;&nbsp;[4.2 Write and Read Atom  XML records](#atomR-create)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.2.1 Atom Feed](#atom4R-create-atom-feed)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.2.2 Atom Entry](#atom4R-create-atom-entry)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.2.3 Dublin Core Entry](#atom4R-create-dc-entry)<br/>
&nbsp;&nbsp;&nbsp;[4.3 Publish Atom XML records](#atom4R-publish)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.3.1 SWORD API for Dataverse](#atom4R-publish-sword-dataverse)<br/>
[**5. Issue reporting**](#package_issues)<br/>

<a name="package_overview"/>

### 1. Overview and vision

***

The [atom4R](https://doi.org/10.5281/zenodo.3970170) package rovides tools to read/write/publish metadata based on the [Atom XML syndication format](https://www.ietf.org/rfc/rfc4287). This includes support of [Dublin Core XML implementation](https://www.dublincore.org/specifications/dublin-core/dc-xml-guidelines/), and a client to APIs implementing the AtomPub SWORD API specification.

[atom4R](https://doi.org/10.5281/zenodo.3970170) is jointly developed together with the [geoflow](https://github.com/eblondel/geoflow) which intends to facilitate and automate the production of geographic metadata documents and their associated datasources, where [atom4R](https://doi.org/10.5281/zenodo.3970170) is used to assign DOIs and cross-reference these DOIs in other metadata documents such as geographic metadata (ISO 19115/19139) hosted in metadata catalogues and open data portals.

<a name="package_status"/>

### 2. Development status

***

* June 2020: Inception. Code source managed on GitHub. 
* Coming soon: Publication on CRAN.

<a name="package_credits"/>

### 3. Credits

***

(c) 2020, Emmanuel Blondel

Package distributed under MIT license.

If you use ``atom4R``, i would be very grateful if you can add a citation in your published work. By citing ``atom4R``, beyond acknowledging the work, you contribute to make it more visible and guarantee its growing and sustainability. For citation, please use the DOI: [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.3970170.svg)](https://doi.org/10.5281/zenodo.3970170)

<a name="user_guide"/>

### 4. User guide

***

<a name="install_guide"/>

#### 4.1 How to install atom4R in R

For now, the package can be installed from Github

```R
install.packages("devtools")
```

Once the devtools package loaded, you can use the install_github to install ``atom4R``. By default, package will be installed from ``master`` which is the current version in development (likely to be unstable). 

```R
require("devtools")
install_github("eblondel/atom4R")
```

<a name="atom4R-create"/>

#### 4.2 Write and read Atom XML records

TODO

<a name="atom4R-create-atom-feed"/>

**4.2.1 Atom Feed**

TODO

<a name="atom4R-create-atom-entry"/>

**4.2.2 Atom Entry**

TODO

<a name="atom4R-create-dc-entry"/>

**4.2.3 Dublin Core Entry**

TODO

<a name="atom4R-publish"/>

#### 4.3 Publish Atom XML records with AtomPub

TODO

<a name="atom4R-publish-sword-dataverse"/>

**4.3.1 SWORD API for Dataverse**

TODO

<a name="package_issues"/>

### 5. Issue reporting

***

Issues can be reported at https://github.com/eblondel/atom4R/issues