Welcome to the GeoTriples-Hadoop wiki!


## The Tool Geotriples

The tool Geotriples is an open-source tool that publishing geospatial data as Linked Open Geospatial Data, is distributed freely according to the Mozilla Public License v2.0 and is available at https://github.com/LinkedEOData/GeoTriples. The tool generates automatically stR2RML and stRML mappings for publishing data that reside in spatially-enabled databases and raw files, and it can process such mapping for producing an RDF graph that follow the GeoSPARQL or any other vocabulary. The input data for Geotriples can be geospatial data and metadata stored in ESRI Shapefiles, GML, KML, GeoJSON, CSV documents or relational databases.


## RML mapping

GeoTriples supports the stRML mapping language which is an extended version of RML mapping language. In particular, it extends the RML processor to address the spatial information using the transformation functions. RML is defined as a superset language of R2RML. The strong point of RML, is that is designed to allow the process of data that do not necessarily rely in tables and thus not having an explicit iteration pattern.


An example RML mapping can be the following

<pre>
<code>&lt;#AFG_adm1&gt;
rml:logicalSource [
  rml:source "/AFG_adm_shp/AFG_adm1.shp";
  rml:referenceFormulation ql:SHP;
  rml:iterator "AFG_adm1";
];
rr:subjectMap [
  rr:template "http://geotriples-hadoop.di.uoa.gr/{filename}/id/{GeoTriplesID}";
  rr:class onto:AFG_adm1;
];
rr:predicateObjectMap [
  rr:predicateMap [ rr:constant onto:hasID_0 ];
  rr:objectMap [
     rr:datatype  xsd:long;
     rml:reference "ID_0";
  ];
];
rr:predicateObjectMap [
  rr:predicateMap [ rr:constant onto:hasISO ];
  rr:objectMap [
     rr:datatype  xsd:string;
     rml:reference "ISO";
  ];
];
rr:predicateObjectMap [
  rr:predicateMap [ rr:constant onto:hasNAME_0 ];
  rr:objectMap [
     rr:datatype  xsd:string;
     rml:reference "NAME_0";
  ];
];
rr:predicateObjectMap [
  rr:predicateMap [ rr:constant onto:hasID_1 ];
  rr:objectMap [
     rr:datatype  xsd:long;
     rml:reference "ID_1";
  ];
];
rr:predicateObjectMap [
  rr:predicateMap [ rr:constant onto:hasNAME_1 ];
  rr:objectMap [
     rr:datatype  xsd:string;
     rml:reference "NAME_1";
  ];
];
rr:predicateObjectMap [
  rr:predicateMap [ rr:constant onto:hasHASC_1 ];
  rr:objectMap [
     rr:datatype  xsd:string;
     rml:reference "HASC_1";
  ];
];
rr:predicateObjectMap [
  rr:predicateMap [ rr:constant onto:hasCCN_1 ];
  rr:objectMap [
     rr:datatype  xsd:long;
     rml:reference "CCN_1";
  ];
];
rr:predicateObjectMap [
  rr:predicateMap [ rr:constant onto:hasCCA_1 ];
  rr:objectMap [
     rr:datatype  xsd:string;
     rml:reference "CCA_1";
  ];
];
rr:predicateObjectMap [
  rr:predicateMap [ rr:constant onto:hasTYPE_1 ];
  rr:objectMap [
     rr:datatype  xsd:string;
     rml:reference "TYPE_1";
  ];
];
rr:predicateObjectMap [
  rr:predicateMap [ rr:constant onto:hasENGTYPE_1 ];
  rr:objectMap [
     rr:datatype  xsd:string;
     rml:reference "ENGTYPE_1";
  ];
];
rr:predicateObjectMap [
  rr:predicateMap [ rr:constant onto:hasNL_NAME_1 ];
  rr:objectMap [
     rr:datatype  xsd:string;
     rml:reference "NL_NAME_1";
  ];
];
rr:predicateObjectMap [
  rr:predicateMap [ rr:constant onto:hasVARNAME_1 ];
  rr:objectMap [
     rr:datatype  xsd:string;
     rml:reference "VARNAME_1";
  ];
];
rr:predicateObjectMap [
  rr:predicateMap [ rr:constant ogc:hasGeometry ];
  rr:objectMap [
     rr:template "http://geotriples-hadoop.di.uoa.gr/{filename}/Geometry/{GeoTriplesID}";
  ];
].

&lt;#AFG_adm1_Geometry&gt;
rml:logicalSource [
  rml:source "/AFG_adm_shp/AFG_adm1.shp";
  rml:referenceFormulation ql:SHP;
  rml:iterator "AFG_adm1";
];
rr:subjectMap [
  rr:template "http://geotriples-hadoop.di.uoa.gr/{filename}/Geometry/{GeoTriplesID}";
  rr:class ogc:Geometry;
];
rr:predicateObjectMap [
  rr:predicateMap [ rr:constant ogc:dimension ];
  rr:objectMap [
     rr:datatype  xsd:integer;
     rrx:function rrxf:dimension;
     rrx:argumentMap ( [ rml:reference "the_geom"; ] );
  ];
];
rr:predicateObjectMap [
  rr:predicateMap [ rr:constant ogc:is3D ];
  rr:objectMap [
     rr:datatype  xsd:boolean;
     rrx:function rrxf:is3D;
     rrx:argumentMap ( [ rml:reference "the_geom"; ] );
  ];
];
rr:predicateObjectMap [
  rr:predicateMap [ rr:constant ogc:isEmpty ];
  rr:objectMap [
     rr:datatype  xsd:boolean;
     rrx:function rrxf:isEmpty;
     rrx:argumentMap ( [ rml:reference "the_geom"; ] );
  ];
];
rr:predicateObjectMap [
  rr:predicateMap [ rr:constant ogc:isSimple ];
  rr:objectMap [
     rr:datatype  xsd:boolean;
     rrx:function rrxf:isSimple;
     rrx:argumentMap ( [ rml:reference "the_geom"; ] );
  ];
];
rr:predicateObjectMap [
  rr:predicateMap [ rr:constant ogc:coordinateDimension ];
  rr:objectMap [
     rr:datatype  xsd:integer;
     rrx:function rrxf:coordinateDimension;
     rrx:argumentMap ( [ rml:reference "the_geom"; ] );
  ];
];
rr:predicateObjectMap [
  rr:predicateMap [ rr:constant ogc:spatialDimension ];
  rr:objectMap [
     rr:datatype  xsd:integer;
     rrx:function rrxf:spatialDimension;
     rrx:argumentMap ( [ rml:reference "the_geom"; ] );
  ];
].
</code>
</pre>

RML uses the property <code>rml:source</code> to define the source for the mappings. The source can be a JDBC URL for a relational database, a Shapefile, an XML, JSON or CSV file, in our example the source is a Shapefile (Na poume apo pou to phrame). The iterator property <code>rml:iterator</code> defines the iterating pattern in order to process non-relational structured files. Our example contaims two triples maps: <#AFG_adm1> and <#AFG_adm1_Geometry>. Both triples maps uses an iterator denoted by <code>rml:referenceFormulation></code>, as the base iterator pattern that will be used by the mapping processor module for the generation of the graph. The value of <code>rml:reference</code> property extends the iterator in order to point at an element.


## How this implementation extends Geotriples

This implementation offers Geotriples the ability to process big data. GeoTriples process geospatial data and metadata from ESRI Shapefiles, GML, KML, GeoJSON, CSV documents or relational database and publish that data as Linked Open Geospatial Data. This implementation extends GeoTriples and enables the ability to process the aforementioned data types over the Apache Hadoop.... (To pws mas boh8aei auth h dunatotha... isws otan exoume apotelesmata baloume ena polu mikro paradeigma)

## Supported Filetypes

In this version, Geotriples-Hadoop supports two filetypes: ESRI Shapefiles and CSV documents. The processing of ESRI Shapefiles is by means of an external library that extend Hadoop and enable users to read shapefiles placed in HDFS. (Anafora sthn allh biblio8hkh)

## Installation

### Prerequisites
At least:
* Java version: 7.0 <-- nomizw xreiazetai java 8 gt to Shapefile module xrisimopoiei java 8
* Apache Maven: 3.x 

###Quickstart
Assuming git, Maven and Java installed:

<pre>
<code>
$ git clone https://github.com/dimitrianos/GeoTriples-Hadoop.git
$ cd GeoTriples-Hadoop/
$ mvn package # skip tests using: mvn package -DskipTests
$ hadoop jar target/geotriples-hadoop-version
</code>
</pre>

Diadikasia se debian (paradoxi)

An xreiazetai ti configuration prepei na orisei kaneis

Paradoxi oti exoume hadoop cluster stimeno, tote to mono pou prepei na kanoume einai to hadoop jar mplampla