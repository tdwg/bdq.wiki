# Vocabularies needed for Darwin Core terms
List of the terms in the Darwin Core standard that have been identified as needing vocabularies of values. The list is based on the definitions and common use of the terms across the community and on the needs identified by Task Group 2 Tests & Assertions.

<table>
  <tr>
    <th align="left" style="width:10%"><b>Class</b></th>
    <th align="left" style="width:50%"><b>Term</b></th>
    <th align="center"><b>Needs vocabulary from definition / community use</b></th>
    <th align="center"><b>Needs vocabulary for core tests</b></th>
    <th align="left"><b>Relevant tests</b></th>
    <th align="left"><b>Recommended vocabulary</b></th>
  </tr>
  <tr>
    <td rowspan="3" style="width:10%"><i><b>Record-level</b></i></td>
    <td>dcterms:type</td>
    <td align="center"> :heavy_check_mark:
    <td><td>
    <td>
      <a href="http://dublincore.org/documents/dcmi-type-vocabulary/#H7">
       DCMI Type Vocabulary
      </a>
     </td>
  </tr>
  <tr>
    <td>dcterms:language</td>
    <td align="center"> :heavy_check_mark:
    <td><td>
    <td>RFC 4646</td>
  </tr>
  <tr>
    <td>basisOfRecord</td>
    <td align="center"> :heavy_check_mark:
    <td align="center"> :heavy_check_mark:
    <td>
    <td>
      <a href="http://rs.tdwg.org/dwc/terms/index.htm">
       Darwin Core classes
      </a>
     </td>
  </tr>
  <tr>
    <td rowspan="7"><i><b>Occurrence</b></i></td>
    <td>sex</td>
    <td align="center"> :heavy_check_mark:
    <td><td><td>
    </td>
  </tr>
  <tr>
    <td>lifeStage</td>
    <td align="center"> :heavy_check_mark:
    <td><td><td>
  </tr>
  <tr>
    <td>reproductiveCondition</td>
    <td align="center"> :heavy_check_mark:
    <td><td><td>
  </tr>
  <tr>
    <td>behavior</td>
    <td align="center"> :heavy_check_mark:
    <td><td><td>
  </tr>
  <tr>
    <td>establishmentMeans *</td>
    <td align="center"> :heavy_check_mark:
    <td><td><td>
  </tr>
  <tr>
    <td>occurrenceStatus *</td>
    <td align="center"> :heavy_check_mark:
    <td><td><td>
  </tr>
  <tr>
    <td>disposition</td>
    <td align="center"> :heavy_check_mark:
    <td><td><td>
  </tr>
  <tr>
    <td><i><b>Organism</b></i></td>
    <td>organismScope</td>
    <td align="center"> :heavy_check_mark:
    <td><td><td>
    </td>
  </tr>
  <tr>
    <td><i><b>Event</b></i></td>
    <td>sampleSizeUnit</td>
    <td align="center"> :heavy_check_mark:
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
    <td align="center"> :heavy_check_mark:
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
    <td><td>
    <td>
      <a href="http://www.getty.edu/research/tools/vocabularies/tgn/">
       Getty Thesaurus of Geographic Names
       </a>
    </td>
  </tr>
  <tr>
    <td>waterbody</td>
    <td align="center"> :heavy_check_mark:
    <td><td>
    <td>
      <a href="http://www.getty.edu/research/tools/vocabularies/tgn/">
       Getty Thesaurus of Geographic Names
       </a>
    </td>
  </tr>
  <tr>
    <td>islandGroup</td>
    <td align="center"> :heavy_check_mark:
    <td><td>
    <td>
      <a href="http://www.getty.edu/research/tools/vocabularies/tgn/">
       Getty Thesaurus of Geographic Names
       </a>
    </td>
  </tr>
  <tr>
    <td>island</td>
    <td align="center"> :heavy_check_mark:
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
    <td><td>
    <td>
      <a href="http://www.getty.edu/research/tools/vocabularies/tgn/">
       Getty Thesaurus of Geographic Names
       </a>
    </td>
  </tr>
  <tr>
    <td>countryCode</td>
    <td align="center"> :heavy_check_mark:
    <td><td>
    <td>
      <a href="https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2">
       ISO 3166-1-alpha-2
       </a>
     </td>
  </tr>
  <tr>
    <td>geodeticDatum</td>
    <td align="center"> :heavy_check_mark:
    <td><td>
    <td>
      <a href="https://www.epsg-registry.org/">
       EPSG
       </a>
    </td>
  </tr>
  <tr>
    <td>verbatimCoordinateSystem</td>
    <td align="center"> :heavy_check_mark:
    <td><td>
    <td></td>
  </tr>
  <tr>
    <td>verbatimSRS</td>
    <td align="center"> :heavy_check_mark:
    <td><td>
    <td>
      <a href="https://www.epsg-registry.org/">
       EPSG
       </a>
    </td>
  </tr>
  <tr>
    <td style="width:50%">georeferenceVerificationStatus</td>
    <td align="center"> :heavy_check_mark:
    <td><td>
    <td>{'requires verification', 'verified by collector', or 'verified by curator' }</td>
  </tr>
  <tr>
    <td><i><b>Identification</b></i></td>
    <td style="width:50%">identificationVerificationStatus</td>
    <td align="center"> :heavy_check_mark:
    <td><td>
    <td>HISPID/ABCD</td>
  </tr>


  </table>

\* this terms are currently in review following......