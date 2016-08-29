Welcome to the GeoTriples-Hadoop wiki!


## The Tool Geotriples

The tool Geotriples is an open-source tool that publishing geospatial data as Linked Open Geospatial Data, is distributed freely according to the Mozilla Public License v2.0 and is available at https://github.com/LinkedEOData/GeoTriples. The tool generates automatically stR2RML and stRML mappings for publishing data that reside in spatially-enabled databases and raw files, and it can process such mapping for producing an RDF graph that follow the GeoSPARQL or any other vocabulary. The input data for Geotriples can be geospatial data and metadata stored in ESRI Shapefiles, GML, KML, GeoJSON, CSV documents or relational databases.


## RML mapping

GeoTriples supports an extended version of RML mapping language by extending the RML processor to address the spatial information. RML is defined as a superset language of R2RML. The strong point of RML, is that is designed to allow the process of data that do not necessarily rely in tables and thus not having an explicit iteration pattern.


An example RML mapping can be the following

> <#AFG_adm1>
> rml:logicalSource [
>   rml:source "/Users/admin/Downloads/AFG_adm_shp/AFG_adm1.shp";
>   rml:referenceFormulation ql:SHP;
>   rml:iterator "AFG_adm1";
> ];
> rr:subjectMap [
>   rr:template "http://geotriples-hadoop.di.uoa.gr/{filename}/id/{GeoTriplesID}";
>   rr:class onto:AFG_adm1;
> ];
> rr:predicateObjectMap [
>   rr:predicateMap [ rr:constant onto:hasID_0 ];
>   rr:objectMap [
>      rr:datatype  xsd:long;
>      rml:reference "ID_0";
>   ];
> ];
> rr:predicateObjectMap [
>   rr:predicateMap [ rr:constant onto:hasISO ];
>   rr:objectMap [
>      rr:datatype  xsd:string;
>      rml:reference "ISO";
>   ];
> ];
> rr:predicateObjectMap [
>   rr:predicateMap [ rr:constant onto:hasNAME_0 ];
>   rr:objectMap [
>      rr:datatype  xsd:string;
>      rml:reference "NAME_0";
>   ];
> ];
> rr:predicateObjectMap [
>   rr:predicateMap [ rr:constant onto:hasID_1 ];
>   rr:objectMap [
>      rr:datatype  xsd:long;
>      rml:reference "ID_1";
>   ];
> ];
> rr:predicateObjectMap [
>   rr:predicateMap [ rr:constant onto:hasNAME_1 ];
>   rr:objectMap [
>      rr:datatype  xsd:string;
>      rml:reference "NAME_1";
>   ];
> ];
> rr:predicateObjectMap [
>   rr:predicateMap [ rr:constant onto:hasHASC_1 ];
>   rr:objectMap [
>      rr:datatype  xsd:string;
>      rml:reference "HASC_1";
>   ];
> ];
> rr:predicateObjectMap [
>   rr:predicateMap [ rr:constant onto:hasCCN_1 ];
>   rr:objectMap [
>      rr:datatype  xsd:long;
>      rml:reference "CCN_1";
>   ];
> ];
> rr:predicateObjectMap [
>   rr:predicateMap [ rr:constant onto:hasCCA_1 ];
>   rr:objectMap [
>      rr:datatype  xsd:string;
>      rml:reference "CCA_1";
>   ];
> ];
> rr:predicateObjectMap [
>   rr:predicateMap [ rr:constant onto:hasTYPE_1 ];
>   rr:objectMap [
>      rr:datatype  xsd:string;
>      rml:reference "TYPE_1";
>   ];
> ];
> rr:predicateObjectMap [
>   rr:predicateMap [ rr:constant onto:hasENGTYPE_1 ];
>   rr:objectMap [
>      rr:datatype  xsd:string;
>      rml:reference "ENGTYPE_1";
>   ];
> ];
> rr:predicateObjectMap [
>   rr:predicateMap [ rr:constant onto:hasNL_NAME_1 ];
>   rr:objectMap [
>      rr:datatype  xsd:string;
>      rml:reference "NL_NAME_1";
>   ];
> ];
> rr:predicateObjectMap [
>   rr:predicateMap [ rr:constant onto:hasVARNAME_1 ];
>   rr:objectMap [
>      rr:datatype  xsd:string;
>      rml:reference "VARNAME_1";
>   ];
> ];
> rr:predicateObjectMap [
>   rr:predicateMap [ rr:constant ogc:hasGeometry ];
>   rr:objectMap [
>      rr:template "http://geotriples-hadoop.di.uoa.gr/{filename}/Geometry/{GeoTriplesID}";
>   ];
> ].

> <#AFG_adm1_Geometry>
> rml:logicalSource [
>   rml:source "/Users/admin/Downloads/AFG_adm_shp/AFG_adm1.shp";
>   rml:referenceFormulation ql:SHP;
>   rml:iterator "AFG_adm1";
> ];
> rr:subjectMap [
>   rr:template "http://geotriples-hadoop.di.uoa.gr/{filename}/Geometry/{GeoTriplesID}";
>   rr:class ogc:Geometry;
> ];
> rr:predicateObjectMap [
>   rr:predicateMap [ rr:constant ogc:dimension ];
>   rr:objectMap [
>      rr:datatype  xsd:integer;
>      rrx:function rrxf:dimension;
>      rrx:argumentMap ( [ rml:reference "the_geom"; ] );
>   ];
> ];
> rr:predicateObjectMap [
>   rr:predicateMap [ rr:constant ogc:is3D ];
>   rr:objectMap [
>      rr:datatype  xsd:boolean;
>      rrx:function rrxf:is3D;
>      rrx:argumentMap ( [ rml:reference "the_geom"; ] );
>   ];
> ];
> rr:predicateObjectMap [
>   rr:predicateMap [ rr:constant ogc:isEmpty ];
>   rr:objectMap [
>      rr:datatype  xsd:boolean;
>      rrx:function rrxf:isEmpty;
>      rrx:argumentMap ( [ rml:reference "the_geom"; ] );
>   ];
> ];
> rr:predicateObjectMap [
>   rr:predicateMap [ rr:constant ogc:isSimple ];
>   rr:objectMap [
>      rr:datatype  xsd:boolean;
>      rrx:function rrxf:isSimple;
>      rrx:argumentMap ( [ rml:reference "the_geom"; ] );
>   ];
> ];
> rr:predicateObjectMap [
>   rr:predicateMap [ rr:constant ogc:coordinateDimension ];
>   rr:objectMap [
>      rr:datatype  xsd:integer;
>      rrx:function rrxf:coordinateDimension;
>      rrx:argumentMap ( [ rml:reference "the_geom"; ] );
>   ];
> ];
> rr:predicateObjectMap [
>   rr:predicateMap [ rr:constant ogc:spatialDimension ];
>   rr:objectMap [
>      rr:datatype  xsd:integer;
>      rrx:function rrxf:spatialDimension;
>      rrx:argumentMap ( [ rml:reference "the_geom"; ] );
>   ];
> ].



Ti diaforetiko kanoume

Ti typous arxeiwn support

Pos to kanoume build.
Maven 3
Java 7

Diadikasia se debian (paradoxi)

An xreiazetai ti configuration prepei na orisei kaneis

Paradoxi oti exoume hadoop cluster stimeno, tote to mono pou prepei na kanoume einai to hadoop jar mplampla