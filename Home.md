# Latimer Core Guidance Documentation

## About the Wiki 

This wiki is intended to support the [normative definitions](https://github.com/tdwg/rs.tdwg.org/blob/latimer/process/page_build_scripts/index.md) by providing further information on the terms and concepts represented in the Latimer Core (LtC) standard, and guidance on how the standard may be used in practice. The wiki content does not form part of the LtC standard itself (it is non-normative)  and may be modified, improved and extended over time.


# Versions


## Wiki


### Version History

At each major standard archive milestone the wiki is also archived and its version number updated.



* Current Live Version - 1.0
* Current Draft Version (This document) - 1.1


## Standard


### Version History


<table>
  <tr>
   <td><strong>Version number</strong>
   </td>
   <td><strong>Archive Date</strong>
   </td>
   <td><strong>Review Purpose</strong>
   </td>
   <td><strong>Contributors</strong>
   </td>
   <td><strong>Status</strong>
   </td>
  </tr>
  <tr>
   <td>1.x
   </td>
   <td>TBD
   </td>
   <td>Ratification
   </td>
   <td>
   </td>
   <td>Pending
   </td>
  </tr>
  <tr>
   <td>1.x
   </td>
   <td>TBD
   </td>
   <td>Public Review
   </td>
   <td>
   </td>
   <td>Pending 
   </td>
  </tr>
  <tr>
   <td>1.1
   </td>
   <td>2023-xx-xx
   </td>
   <td>Expert Review
   </td>
   <td>Matt Woodburn, Jutta Buschbom, Sarah Vincent, Kate Webbink, Maarten Trekels, Janeen Jones, Sharon Grant, Ben Norton, Ian Engelbrecht, Robert Sanderson
   </td>
   <td>In progress
   </td>
  </tr>
  <tr>
   <td>1.0
   </td>
   <td>2022-06-10
   </td>
   <td>Working Group Proposal
   </td>
   <td>Matt Woodburn, Jutta Buschbom, Sarah Vincent, Kate Webbink, Maarten Trekels, Janeen Jones, Sharon Grant
   </td>
   <td><a href="https://github.com/tdwg/cd/blob/master/Ltc_wiki_v1.pdf">Archived</a>
   </td>
  </tr>
  <tr>
   <td>0.1
   </td>
   <td>2022-02-10
   </td>
   <td>Original Draft
   </td>
   <td>Matt Woodburn, Jutta Buschbom, Sarah Vincent, Kate Webbink, Maarten Trekels, Janeen Jones, Sharon Grant, David Bloom, Gabi Droege
   </td>
   <td>Complete
   </td>
  </tr>
</table>



### Version 1 rationale

The classes and properties in the first version of the LtC standard were primarily intended to allow for the description of natural history collections, as such they reflect the categories of specimens, objects and items most usually associated with them. This should however, not in any way preclude future developments by other expert groups to include different types of collections.


### Future components/discussions

[Move section towards end of wiki + explain]

In addition to the version of Latimer Core explained in the wiki, the Latimer Core Task Group discussed other classes and terms to provide users with ways to describe other aspects of collections in more detail when relevant or possible.  These other classes were excluded from the initially proposed version of the standard because they were either not found to be critically necessary for the known needs and use cases, or needed further investigation and definition.  If such needs or use cases arise in the future, though, relevant notes are highlighted here.

**Activity and PersonActivity**



* Activity and PersonActivity

<table>
  <tr>
   <td>
<ul>

<li>Class Name
</li>
</ul>
   </td>
   <td>
<ul>

<li>Range (i.e., other classes to which this class can be attached)
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td>
<ul>

<li>Activity
</li>
</ul>
   </td>
   <td>
<ul>

<li>Event, ObjectGroup
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td>
<ul>

<li>PersonActivity
</li>
</ul>
   </td>
   <td>
<ul>

<li>Activity, Event, MeasurementOrFact, ObjectGroup, OrganisationalUnit, RecordLevel
</li>
</ul>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td>
<ul>

<li>Class Name
</li>
</ul>
   </td>
   <td>
<ul>

<li>Class-level Properties
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td>
<ul>

<li>Activity
</li>
</ul>
   </td>
   <td>
<ul>

<li>Identifier, PersonActivity
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td>
<ul>

<li>PersonActivity
</li>
</ul>
   </td>
   <td>
<ul>

<li>Address, ContactDetail, Identifier, Person, Reference, TemporalCoverage
</li>
</ul>
   </td>
  </tr>
</table>


**Connection between Latimer Core (ltc) and Audiovisual Core (aud)**


* [See github issue 369](https://github.com/tdwg/cd/issues/369)

