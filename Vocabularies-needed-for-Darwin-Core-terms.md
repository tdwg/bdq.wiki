# Vocabularies needed for Darwin Core terms
List of the terms in the Darwin Core standard that have been identified as needing vocabularies of values. The list is based on the definitions and common use of the terms across the community and on the needs identified by [Task Group 2 Tests & Assertions](https://github.com/tdwg/bdq/tree/master/tg2).

<table>
  <tr>
    <th align="left" style="width:10%"><b>Class</b></th>
    <th align="left"><b>Term</b></th>
    <th align="center"><b>Vocabulary needed for Core Tests</b></th>
    <th align="left"><b>Relevant tests</b></th>
    <th align="left"><b>Recommended vocabulary</b></th>
  </tr>
  <tr>
    <td rowspan="4"><i><b>Record-level</b></i></td>
    <td>dcterms:type</td>
    <td><td>
    <td>
      <a href="http://dublincore.org/documents/dcmi-type-vocabulary/#H7">
       DCMI Type Vocabulary
      </a>
     </td>
  </tr>
  <tr>
    <td>dcterms:language</td>
    <td><td>
    <td>RFC 4646</td>
  </tr>
  <tr>
    <td>dcterms:license</td>
    <td align="center"> :heavy_check_mark:
    <td> <a href="https://github.com/tdwg/bdq/issues/38">
         [1] </a> ,
         <a href="https://github.com/tdwg/bdq/issues/133">
         [2] </a>
    </td>
    <td>
       <a href="https://creativecommons.org/">
       Creative Commons
      </a>
    </td>
  </tr>
  <tr>
    <td>basisOfRecord</td>
    <td align="center"> :heavy_check_mark:
    <td> <a href="https://github.com/tdwg/bdq/issues/104">
         [1] </a> ,
         <a href="https://github.com/tdwg/bdq/issues/63">
         [2] </a>
    </td>
    <td>
      <a href="http://rs.tdwg.org/dwc/terms/index.htm">
       Darwin Core classes
      </a>
     </td>
  </tr>
  <tr>
    <td rowspan="7"><i><b>Occurrence</b></i></td>
    <td>sex</td>
    <td><td><td>
    </td>
  </tr>
  <tr>
    <td>lifeStage</td>
    <td><td><td>
  </tr>
  <tr>
    <td>reproductiveCondition</td>
    <td><td><td>
  </tr>
  <tr>
    <td>behavior</td>
    <td><td><td>
  </tr>
  <tr>
    <td>establishmentMeans *</td>
    <td><td><td>
  </tr>
  <tr>
    <td>occurrenceStatus *</td>
    <td align="center"> :heavy_check_mark:
    <td> <a href="https://github.com/tdwg/bdq/issues/116">
         [1] </a> ,
         <a href="https://github.com/tdwg/bdq/issues/115">
         [2] </a> ,
         <a href="https://github.com/tdwg/bdq/issues/75">
         [3] </a>
    </td>
    <td>
  </tr>
  <tr>
    <td>disposition</td>
    <td><td><td>
  </tr>
  <tr>
    <td><i><b>Organism</b></i></td>
    <td>organismScope</td>
    <td><td><td>
    </td>
  </tr>
  <tr>
    <td><i><b>Event</b></i></td>
    <td>sampleSizeUnit</td>
    <td><td>
    <td>
       <a href="http://www.wurvoc.org/vocabularies/om-1.8/">
       Ontology of Units of Measure
       </a>
      </td>
  </tr>
  <tr>
    <td rowspan="11"><i><b>Location</b></i></td>
    <td>higherGeographyID</td>
    <td><td>
    <td>
      <a href="http://www.getty.edu/research/tools/vocabularies/tgn/">
       Getty Thesaurus of Geographic Names
       </a>
    </td>
  </tr>
   <tr>
    <td>continent</td>
    <td align="center"> :heavy_check_mark:
    <td> <a href="https://github.com/tdwg/bdq/issues/95">
         [1] </a>,
         <a href="https://github.com/tdwg/bdq/issues/139">
         [2] </a>,
         <a href="https://github.com/tdwg/bdq/issues/118">
         [3] </a>
    <td>
      <a href="http://www.getty.edu/research/tools/vocabularies/tgn/">
       Getty Thesaurus of Geographic Names
       </a>
    </td>
  </tr>
  <tr>
    <td>waterbody</td>
    <td><td>
    <td>
      <a href="http://www.getty.edu/research/tools/vocabularies/tgn/">
       Getty Thesaurus of Geographic Names
       </a>
    </td>
  </tr>
  <tr>
    <td>islandGroup, island</td>
    <td><td>
    <td>
      <a href="http://www.getty.edu/research/tools/vocabularies/tgn/">
       Getty Thesaurus of Geographic Names
       </a>
    </td>
  </tr>
  <tr>
    <td>country</td>
    <td align="center"> :heavy_check_mark:
    <td> <a href="https://github.com/tdwg/bdq/issues/21">
         [1] </a>,
         <a href="https://github.com/tdwg/bdq/issues/95">
         [2] </a>,
         <a href="https://github.com/tdwg/bdq/issues/139">
         [3] </a>,
         <a href="https://github.com/tdwg/bdq/issues/118">
         [4] </a>
    <td>
      <a href="http://www.getty.edu/research/tools/vocabularies/tgn/">
       Getty Thesaurus of Geographic Names
       </a>
    </td>
  </tr>
  <tr>
    <td>countryCode</td>
    <td align="center"> :heavy_check_mark:
    <td> <a href="https://github.com/tdwg/bdq/issues/95">
         [1] </a>,
         <a href="https://github.com/tdwg/bdq/issues/139">
         [2] </a>,
         <a href="https://github.com/tdwg/bdq/issues/118">
         [3] </a>
    </td>
    <td>
      <a href="https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2">
       ISO 3166-1-alpha-2
       </a>
     </td>
  </tr>
  <tr>
    <td>stateProvince, county, municipality</td>
    <td align="center"> :heavy_check_mark:
    <td> <a href="https://github.com/tdwg/bdq/issues/95">
         [1] </a>,
         <a href="https://github.com/tdwg/bdq/issues/139">
         [2] </a>,
         <a href="https://github.com/tdwg/bdq/issues/118">
         [3] </a>,
         <a href="https://github.com/tdwg/bdq/issues/56">
         [4] </a>
    </td>
    <td>
      <a href="http://www.getty.edu/research/tools/vocabularies/tgn/">
       Getty Thesaurus of Geographic Names
       </a>
    </td>
  </tr>
  <tr>
    <td>geodeticDatum</td>
    <td align="center"> :heavy_check_mark:
    <td> <a href="https://github.com/tdwg/bdq/issues/102">
         [1] </a> ,
         <a href="https://github.com/tdwg/bdq/issues/60">
         [2] </a> ,
         <a href="https://github.com/tdwg/bdq/issues/59">
         [3] </a>,
         <a href="https://github.com/tdwg/bdq/issues/56">
         [4] </a>,
         <a href="https://github.com/tdwg/bdq/issues/51">
         [5] </a>
    </td>
    <td>
      <a href="https://www.epsg-registry.org/">
       EPSG
       </a>
    </td>
  </tr>
  <tr>
    <td>verbatimCoordinateSystem</td>
    <td><td>
    <td></td>
  </tr>
  <tr>
    <td>verbatimSRS</td>
    <td><td>
    <td>
      <a href="https://www.epsg-registry.org/">
       EPSG
       </a>
    </td>
  </tr>
  <tr>
    <td>georeferenceVerificationStatus</td>
    <td><td>
    <td>{'requires verification', 'verified by collector', or 'verified by curator' }</td>
  </tr>
  <tr>
    <td rowspan="2"><i><b>Identification</b></i></td>
    <td>identificationVerificationStatus</td>
    <td><td>
    <td>HISPID/ABCD</td>
  </tr>
  <tr>
    <td>identificationQualifier</td>
    <td align="center"> :heavy_check_mark:
    <td> <a href="https://github.com/tdwg/bdq/issues/106">
         [1] </a>,
         <a href="https://github.com/tdwg/bdq/issues/97">
         [2] </a>
    </td>
    <td></td>
  </tr>  
  <tr>
    <td rowspan="8"><i><b>Taxon</b></i></td>
    <td>taxonID, scientificNameID, acceptedNameUsageID, originalNameUsageID, taxonConceptID</td>
    <td align="center"> :heavy_check_mark:
    <td> <a href="https://github.com/tdwg/bdq/issues/70">
         [1] </a>,
         <a href="https://github.com/tdwg/bdq/issues/57">
         [2] </a>,
         <a href="https://github.com/tdwg/bdq/issues/71">
         [3] </a>
    </td>
    <td></td>
  </tr>  
  <tr>
    <td>higherClassification, kingdom, phylum, class, order, family</td>
    <td align="center"> :heavy_check_mark:
    <td> <a href="https://github.com/tdwg/bdq/issues/70">
         [1] </a> ,
         <a href="https://github.com/tdwg/bdq/issues/123">
         [2] </a>,
         <a href="https://github.com/tdwg/bdq/issues/81">
         [3] </a>,
         <a href="https://github.com/tdwg/bdq/issues/22">
         [4] </a>,
         <a href="https://github.com/tdwg/bdq/issues/77">
         [5] </a>,
         <a href="https://github.com/tdwg/bdq/issues/83">
         [6] </a>,
         <a href="https://github.com/tdwg/bdq/issues/28">
         [7] </a>,
         <a href="https://github.com/tdwg/bdq/issues/57">
         [8] </a>
    </td>
    <td></td>
 </tr>
 <tr>
    <td>genus, subgenus, specificEpithet, infraspecificEpithet</td>
    <td align="center"> :heavy_check_mark:
    <td> <a href="https://github.com/tdwg/bdq/issues/70">
         [1] </a>,
         <a href="https://github.com/tdwg/bdq/issues/122">
         [2] </a>,
         <a href="https://github.com/tdwg/bdq/issues/46">
         [3] </a>,
         <a href="https://github.com/tdwg/bdq/issues/45">
         [4] </a>,
         <a href="https://github.com/tdwg/bdq/issues/57">
         [5] </a>,
         <a href="https://github.com/tdwg/bdq/issues/106">
         [6] </a>,
         <a href="https://github.com/tdwg/bdq/issues/97">
         [7] </a>
    </td>
    <td></td>
 </tr>
 <tr>
    <td>scientificName, scientificNameAuthorship</td>
    <td align="center"> :heavy_check_mark:
    <td> <a href="https://github.com/tdwg/bdq/issues/70">
         [1] </a>,
         <a href="https://github.com/tdwg/bdq/issues/46">
         [2] </a>,
         <a href="https://github.com/tdwg/bdq/issues/45">
         [3] </a>,
         <a href="https://github.com/tdwg/bdq/issues/57">
         [4] </a>,
         <a href="https://github.com/tdwg/bdq/issues/71">
         [5] </a>,
         <a href="https://github.com/tdwg/bdq/issues/106">
         [6] </a>,
         <a href="https://github.com/tdwg/bdq/issues/97">
         [7] </a>
    </td>
    <td></td>
 </tr>
 <tr>
    <td>vernacularName</td>
    <td align="center"> :heavy_check_mark:
    <td> <a href="https://github.com/tdwg/bdq/issues/70">
         [1] </a>,
         <a href="https://github.com/tdwg/bdq/issues/57">
         [2] </a>
    </td>
    <td></td>
 </tr>
 <tr>
    <td>taxonRank</td>
    <td align="center"> :heavy_check_mark:
    <td> <a href="https://github.com/tdwg/bdq/issues/162">
         [1] </a> ,
         <a href="https://github.com/tdwg/bdq/issues/163">
         [2] </a>,
         <a href="https://github.com/tdwg/bdq/issues/57">
         [3] </a>
    </td>
    <td></td>
  </tr>
  <tr>
    <td>nomenclaturalCode</td>
    <td><td>
    <td></td>
  </tr>
  <tr>
    <td>taxonomicStatus</td>
    <td><td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="2"><i><b>Measurement OrFact</b></i></td>
    <td>measurementType</td>
    <td><td>
    <td></td>
  </tr>
  <tr>
    <td>measurementUnit</td>
    <td><td>
    <td>
      <a href="https://en.wikipedia.org/wiki/International_System_of_Units#Base_units">
       International System of Units (SI)
       </a>
     </td>
  </tr>
  <tr>
    <td><i><b>Resource Relationship</b></i></td>
    <td>relationshipOfResource</td>
    <td><td>
    <td></td>
  </tr>

 


  </table>

\* These terms are currently in review following the work of the [Invasive Organism Information Task Group](https://www.tdwg.org/community/species/invasive-organisms/) of the Species Information Interest Group