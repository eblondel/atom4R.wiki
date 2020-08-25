# atom4R - Tools to read/write/publish metadata as Atom XML format

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.3970170.svg)](https://doi.org/10.5281/zenodo.3970170)

Provides tools to read/write/publish metadata based on the [Atom XML syndication format](https://www.ietf.org/rfc/rfc4287). This includes support of [Dublin Core XML implementation](https://www.dublincore.org/specifications/dublin-core/dc-xml-guidelines/), and a client to APIs implementing the AtomPub SWORD API specification.

***

If you wish to sponsor ``atom4R``, do not hesitate to [contact me](mailto:emmanuel.blondel1@gmail.com)

Many thanks to the following organizations that have provided fundings for strenghtening the ``atom4R`` package:

<div style="float:left;"><a href="https://www.inrae.fr"><img height=200 width=200 src="https://www.inrae.fr/themes/custom/inrae_socle/logo.svg"></a> <a href="http://www.cnrs.fr"><img src="http://www.cnrs.fr/themes/custom/cnrs/logo.svg" height=200 width=200/></a><a href="https://inee.cnrs.fr/fr/zones-ateliers"><img src="https://inee.cnrs.fr/sites/institut_inee/files/inline-images/logo-za_0_0.jpg" height=150 width=300/></a></div>











***

**Table of contents**

[**1. Overview**](#package_overview)<br/>
[**2. Package status**](#package_status)<br/>
[**3. Credits**](#package_credits)<br/>
[**4. User guide**](#user_guide)<br/>
&nbsp;&nbsp;&nbsp;[4.1 Installation](#install_guide)<br/>
&nbsp;&nbsp;&nbsp;[4.2 Write and Read Atom  XML records](#atomR-create)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.2.1 Atom Feed and Entry objects](#atom4R-create-atom)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.2.2 Dublin Core Entry objects](#atom4R-create-dublincore)<br/>
&nbsp;&nbsp;&nbsp;[4.3 Publish Atom XML records](#atom4R-publish)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.3.1 SWORD API for Dataverse](#atom4R-publish-sword-dataverse)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.3.1.1 Create Dataverse record](#atom4R-publish-sword-dataverse-create)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.3.1.2 Read Dataverse record](#atom4R-publish-sword-dataverse-read)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.3.1.3 Update Dataverse record](#atom4R-publish-sword-dataverse-update)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.3.1.4 Delete Dataverse record](#atom4R-publish-sword-dataverse-delete)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.3.1.5 Add/Remove files in a Dataverse record](#atom4R-publish-sword-dataverse-files)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.3.1.6 Publish Dataverse record](#atom4R-publish-sword-dataverse-publish)<br/>
[**5. Issue reporting**](#package_issues)<br/>

<a name="package_overview"/>

### 1. Overview and vision

***

The [atom4R](https://doi.org/10.5281/zenodo.3970170) package provides tools to read/write/publish metadata based on the [Atom XML syndication format](https://www.ietf.org/rfc/rfc4287). This includes support of [Dublin Core XML implementation](https://www.dublincore.org/specifications/dublin-core/dc-xml-guidelines/), and a client to APIs implementing the AtomPub SWORD API specification.

An introduction on the Atom web standard(s), including the Atom XML Syndication format and AtomPub protocol can be found at [https://en.wikipedia.org/wiki/Atom_(Web_standard).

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

<a name="atom4R-create-atom"/>

**4.2.1 Atom Feed and Entry objects**

The below example shows how to create a ``AtomFeed`` object, adding an ``AtomEntry`` to it, how to encode it as XML, and how a ``AtomFeed`` can be read from an  XML.

```R
#encoding
atom <- AtomFeed$new()
atom$setId("my-atom-feed")
atom$setTitle("My Atom feed title")
atom$setSubtitle("MyAtom feed subtitle")
author1 <- AtomAuthor$new(
  name = "John Doe",
  uri = "http://www.atomxml.com/johndoe",
  email = "johndoe@atom4R.com"
)
atom$addAuthor(author1)
author2 <- AtomAuthor$new(
  name = "John Doe's sister",
  uri = "http://www.atomxml.com/johndoesister",
  email = "johndoesister@atom4R.com"
)
atom$addAuthor(author2)
contrib1 <- AtomContributor$new(
  name = "Contrib1",
  uri = "http://www.atomxml.com/contrib1",
  email = "contrib1@atom4R.com"
)
atom$addContributor(contrib1)
contrib2 <- AtomContributor$new(
  name = "Contrib2",
  uri = "http://www.atomxml.com/contrib2",
  email = "contrib2@atom4R.com"
)
atom$addContributor(contrib2)
atom$setIcon("https://via.placeholder.com/300x150.png/03f/fff?text=atom4R")
atom$setSelfLink("http://example.com/atom.feed")
atom$setAlternateLink("http://example.com/my-atom-feed")
atom$addCategory("dataset")
atom$addCategory("spatial")
atom$addCategory("fisheries")

#add entry
entry <- AtomEntry$new()
entry$setId("my-atom-entry")
entry$setTitle("My Atom feed entry")
entry$setSummary("My Atom feed entry very comprehensive abstract")
author1 <- AtomAuthor$new(
  name = "John Doe",
  uri = "http://www.atomxml.com/johndoe",
  email = "johndoe@atom4R.com"
)
entry$addAuthor(author1)
author2 <- AtomAuthor$new(
  name = "John Doe's sister",
  uri = "http://www.atomxml.com/johndoesister",
  email = "johndoesister@atom4R.com"
)
entry$addAuthor(author2)
contrib1 <- AtomContributor$new(
  name = "Contrib1",
  uri = "http://www.atomxml.com/contrib1",
  email = "contrib1@atom4R.com"
)
entry$addContributor(contrib1)
contrib2 <- AtomContributor$new(
  name = "Contrib2",
  uri = "http://www.atomxml.com/contrib2",
  email = "contrib2@atom4R.com"
)
entry$addContributor(contrib2)
entry$addCategory("dataset")
entry$addCategory("spatial")
entry$addCategory("fisheries")

atom$addEntry(entry)

xml <- atom$encode()

#decoding
atom2 <- AtomFeed$new(xml = xml)
xml2 <- atom2$encode()
```

<a name="atom4R-create-dublincore"/>

**4.2.2 Dublin Core Entry objects**

The below example shows how to create a ``DCEntry`` object in R, how to encode it as XML, and how a ``DCEntry`` can be read from an XML. An ``DCEntry`` can be used as ``AtomEntry`` in an ``AtomFeed`` object.

```r
#encoding
dcentry <- DCEntry$new()
dcentry$setId("my-dc-entry")

#fill dc entry
dcentry$addDCDate(Sys.time())
dcentry$addDCTitle("atom4R - Tools to read/write and publish metadata as Atom XML format")
dcentry$addDCType("Software")
creator <- DCCreator$new(value = "Blondel, Emmanuel")
creator$attrs[["affiliation"]] <- "Independent"
dcentry$addDCCreator(creator)
dcentry$addDCSubject("R")
dcentry$addDCSubject("FAIR")
dcentry$addDCSubject("Interoperability")
dcentry$addDCSubject("Open Science")
dcentry$addDCDescription("Atom4R offers tools to read/write and publish metadata as Atom XML syndication format, including Dublin Core entries. Publication can be done using the Sword API which implements AtomPub API specifications")
dcentry$addDCPublisher("GitHub")

funder <- DCContributor$new(value = "CNRS")
dcentry$addDCContributor(funder)
dcentry$addDCRelation("Github repository: https://github.com/eblondel/atom4R")
dcentry$addDCSource("Atom Syndication format - https://www.ietf.org/rfc/rfc4287")
dcentry$addDCSource("AtomPub, The Atom publishing protocol - https://tools.ietf.org/html/rfc5023")
dcentry$addDCSource("Sword API - http://swordapp.org/")
dcentry$addDCSource("Dublin Core Metadata Initiative - https://www.dublincore.org/")
dcentry$addDCSource("Guidelines for implementing Dublin Core in XML - https://www.dublincore.org/specifications/dublin-core/dc-xml-guidelines/")
dcentry$addDCLicense("NONE")
dcentry$addDCRights("MIT License")

xml <- dcentry$encode()

#decoding
dcentry2 <- DCEntry$new(xml = xml)
xml2 <- dcentry2$encode()
```



<a name="atom4R-publish"/>

#### 4.3 Publish Atom XML records with AtomPub

The **Atom Publishing Protocol** (**AtomPub** or **APP**) is a simple [HTTP](https://en.wikipedia.org/wiki/HTTP)-based protocol for creating and updating web resources.

[atom4R](https://doi.org/10.5281/zenodo.3970170) intends to offer a standard R interface to APIs implementing the AtomPub protocol. Among them, one of the key APIs the package is targeting is the [SWORD API](http://swordapp.org/). For the timebeing, [atom4R](https://doi.org/10.5281/zenodo.3970170) offers an R interface to SWORD API v2, taking as main testing plateform the Opensource [Dataverse](https://dataverse.org/). Additional plateforms implementing AtomPub / SWORD are foreseen to be tested depending on user community needs.

<a name="atom4R-publish-sword-dataverse"/>

**4.3.1 SWORD API for Dataverse**

An interface for the Dataverse SWORD API is defined in [atom4R](https://doi.org/10.5281/zenodo.3970170) with the ``SwordDataverseClient``. To connect to Dataverse SWORD API, run the following code (filling your dataverse hostname and user token):

```r
SWORD <- SwordDataverseClient$new(
  hostname = "localhost:8085",
  token = "<token>",
  logger = "DEBUG"
)
```

The following sections detail how to run the SWORD API operations with [atom4R](https://doi.org/10.5281/zenodo.3970170).

<a name="atom4R-publish-sword-dataverse-create"/>

**4.3.1.1. Create Dataverse Record**

To create a Dataverse record, you should specify the ID of the ``dataverse`` (collection) in which you want to deposit the record. The record should be an object of class ``DCEntry``.

```r
#Create with SWORD
out <- SWORD$createDataverseRecord("<dataverse ID>", dcentry)
```

<a name="atom4R-publish-sword-dataverse-read"/>

**4.3.1.2. Read Dataverse Record**

To read/get an existing record, Dataverse SWORD API requires to specify the global Identifier for the previously deposited record. This is represented by a string giving the DOI reserved by Dataverse when the record was created:

```r
#Read with SWORD
out <- SWORD$getDataverseRecord("doi:10.XXX/10XXXX")
```

<a name="atom4R-publish-sword-dataverse-update"/>

**4.3.1.3. Update Dataverse Record**

To update an existing record, Dataverse SWORD API requires to specify the global Identifier for the previously deposited record. This is represented by a string giving the DOI reserved by Dataverse when the record was created:

```r
#Update with SWORD
out <- SWORD$updateDataverseRecord("<dataverse ID>", dcentry, "doi:10.XXX/10XXXX")
```

<a name="atom4R-publish-sword-dataverse-delete"/>

**4.3.1.4. Delete Dataverse Record**

To delete an existing record, Dataverse SWORD API requires to specify the global Identifier for the previously deposited record. This is represented by a string giving the DOI reserved by Dataverse when the record was created:

```r
#Delete with SWORD
out <- SWORD$deleteDataverseRecord("doi:10.XXX/10XXXX")
```

<a name="atom4R-publish-sword-dataverse-files"/>

**4.3.1.5. Add/Remove files in a Dataverse record**

One or files can be added to a Dataverse record. As for the other methods, the global identifier (DOI assigned by Dataverse) is required to locate the record to which files should be added.

```r
SWORD$addFilesToDataverseRecord("doi:10.XXX/10XXXX", files = c("file1", "file2", ...))
```

The files should be added as simple vector giving the file name(s).

In similar way, files can be removed from a Dataverse record. To delete all files:

```r
SWORD$deleteFilesFromDataverseRecord("doi:10.XXX/10XXXX")
```

To delete specific files, use the ``files`` argument, silimarly to ``addFilesToDataverseRecord`` method.

<a name="atom4R-publish-sword-dataverse-publish"/>

**4.3.1.6. Publish Dataverse record**

To publish an existing record, Dataverse SWORD API requires to specify the global Identifier for the previously deposited record. This is represented by a string giving the DOI reserved by Dataverse when the record was created:

```r
#Publish with SWORD
out <- SWORD$publishDataverseRecord("doi:10.XXX/10XXXX")
```

A published record on Dataverse cannot be deleted by yourself. If you want to delete a Dataverse record you should contact your Dataverse administrator. However it is possible to edit a record. Its newer publication will induce the creation of a new record version in Dataverse.



<a name="package_issues"/>

### 5. Issue reporting

***

Issues can be reported at https://github.com/eblondel/atom4R/issues

Related to Dataverse

- Any way to search datasets / get dataset by "other ID" instead of DOI: https://github.com/IQSS/dataverse/issues/6952
- Dataverse QA integration tests with Docker - need of default token: https://github.com/IQSS/dataverse-docker/issues/40 