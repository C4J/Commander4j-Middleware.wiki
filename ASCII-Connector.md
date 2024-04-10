See [[Example Configuration]] for more information on the ASCII Input option.

The ASCII Connector can be used for input and output.

# ASCII Input Configuration
````xml
    <map id="map408" enabled="Y" description="GEN ASCII File Fixed Column to XML">
        <input id="in1" description="Read ASCII Flat File">
            <type>ASCII</type>
            <path>./interface/input/408 (GEN ASCII File Fixed Column)</path>
            <mask/>
            <inputPattern>1-4,18-21</inputPattern>
            <pollingInterval>1000</pollingInterval>
            <XSLT>ASCII_to_XML_Example.xsl</XSLT>
        </input>

        <output id="out1" enabled="Y" description="Write XML">
            <path>./interface/output/408 (GEN XML)</path>
            <type>XML</type>
            <XSLT/>
        </output>
    </map>
````
The unique setting which is important above is the `<inputPattern>1-4,18-21</inputPattern>`. This determines the columns within the input file which are to be read into memory and optionally processed by the XSLT Style Sheet.

The above scenario is documented in some detail within the [[Example Configuration]] page.

# ASCII Output Configuration
````xml
    <map id="map412" enabled="Y" description="GEN XML to ASCII Flat File">
        <input id="in1" description="Read XML File">
            <type>XML</type>
            <path>./interface/input/412 (GEN C4J Prod Dec to ASCII Flat File)</path>
            <mask/>
            <pollingInterval>1000</pollingInterval>
            <XSLT>C4J_PRODDEC_XML_to_ASCII_Flat_File.xsl</XSLT>
        </input>

        <output id="out1" enabled="Y" description="Write ASCII File">
            <path>./interface/output/412 (GEN ASCII Fix Column)</path>
            <type>ASCII</type>
            <outputPattern>1-10,12-21,23-32</outputPattern>
            <XSLT/>
        </output>
    </map>
````

The output connector is very similar to configure and in this example we use a XSL file called to create a Flat ASCII file from a standard Commander4j XML message. The XSL source in this example looks like this.

## Sample XSL File
C4J_PRODDEC_XML_to_ASCII_Flat_File.xsl
````xsl
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform" 
	xmlns:xs="http://www.w3.org/2001/XMLSchema"
	xmlns:c4j="http://www.commander4j.com"
	xmlns:c4j_XSLT_Ext="http://com.commander4j.Transformation"
	exclude-result-prefixes="xs c4j c4j_XSLT_Ext"  version="2.0">
	
	<xsl:output encoding="UTF-8" indent='yes' method="xml" />
	<xsl:strip-space  elements="*"/>
	<xsl:template match="text() | @*"/>
	<xsl:variable name="sscc" select="/message/messageData[1]/productionDeclaration[1]/SSCC"/>

	<xsl:template match="message/messageData/productionDeclaration">
		<data cols="15" rows="1" type="CSV">
		<row id="1">

			<col id="1"><xsl:value-of select="processOrder"/></col>
			<col id="2"><xsl:value-of select="material"/></col>
			<col id="3"><xsl:value-of select="c4j_XSLT_Ext:removeCommas(description)"/></col>
			<col id="4"><xsl:value-of select="floor(number(productionQuantity))"/></col>
			<col id="5"><xsl:value-of select='name' /></col>
			
			<col id="6"><xsl:value-of select="c4j_XSLT_Ext:formatDate(productionDate, 'yyyy-MM-dd''T''HH:mm', 'dd-MMM-yyyy')"/></col>
			<col id="7"><xsl:value-of select="batch"/></col>
			<col id="8"><xsl:value-of select="SSCC"/></col>
			<col id="9"><xsl:value-of select="c4j_XSLT_Ext:formatDate(expiryDate, 'yyyy-MM-dd''T''HH:mm', 'dd-MMM-yyyy')" /></col>
			
			<col id="10"><xsl:value-of select="warehouse"/></col>
			
			<col id="11"><xsl:value-of select="storageLocation"/></col>
			<col id="12"><xsl:value-of select="c4j_XSLT_Ext:formatDate(expiryDate, 'yyyy-MM-dd''T''HH:mm', 'dd-MMM-yyyy')" /></col>
			<col id="13"><xsl:value-of select="c4j_XSLT_Ext:formatDate(productionDate, 'yyyy-MM-dd''T''HH:mm', 'dd-MMM-yyyy')"/></col>
			<col id="14"><xsl:value-of select="old_code"/></col>
			<col id="15"><xsl:value-of select="c4j_XSLT_Ext:subString($sscc, 8, 9)"/></col>
		</row>
		</data>			
	</xsl:template>

</xsl:stylesheet>
````

The above style sheet creates a intermediate XML file which is then passed to the ASCII connector to write the flat file. 

There are some functions used in the code above which are defined within the middleware java library as external routines. These are defined in the [[XSLT External Functions]] page. They are there just for formatting the data and not specifically needed for the connector to work.

Lets work through the sample files to understand what is happening here.

## Sample XML Input File (Commander4j Production Declaration message)
GEN C4J Prod Dec to ASCII Flat File 1.xml
````xml
<?xml version="1.0" encoding="UTF-8"?>
<message>
    <hostRef>service</hostRef>
    <messageRef>12584314</messageRef>
    <interfaceType>Production Declaration</interfaceType>
    <messageInformation>SSCC=350001615021853044</messageInformation>
    <interfaceDirection>Output</interfaceDirection>
    <messageDate>2016-08-01T14:58:16</messageDate>
    <messageData>
        <productionDeclaration>
            <SSCC>350001615021853044</SSCC>
            <processOrder>20725187</processOrder>
            <recipe>100000000028949253</recipe>
            <requiredResource>P2VK1112</requiredResource>
            <material>43170672</material>
            <description>Self Sealing Stem Bolt Small</description>
            <old_code/>
            <ean>07613032213848</ean>
            <variant>00</variant>
            <status>Unrestricted</status>
            <batch>6214093310</batch>
            <batchStatus>Restricted</batchStatus>
            <expiry_Mode>BATCH</expiry_Mode>
            <expiryDate>2018-08-31T00:00:00</expiryDate>
            <location>LONDON</location>
            <name>London</name>
            <gln>5000161800292</gln>
            <plant>0983</plant>
            <warehouse>784</warehouse>
            <storageLocation>0001</storageLocation>
            <storageSection/>
            <storageBin>DESPATCH</storageBin>
            <storageType>PRO</storageType>
            <productionQuantity>5616.000</productionQuantity>
            <productionUOM>EA</productionUOM>
            <confirmed>Y</confirmed>
            <productionDate>2016-08-01T14:58:03</productionDate>
        </productionDeclaration>
    </messageData>
</message>
````

## Intermediate XML (result of appling XSL to input XML message)
````xml
<?xml version="1.0" encoding="UTF-8"?>
<data cols="15" rows="1" type="CSV">
   <row id="1">
      <col id="1">20725187</col>
      <col id="2">43170672</col>
      <col id="3">Self Sealing Stem Bolt Small</col>
      <col id="4">5616</col>
      <col id="5">London</col>
      <col id="6">01-Aug-2016</col>
      <col id="7">6214093310</col>
      <col id="8">350001615021853044</col>
      <col id="9">31-Aug-2018</col>
      <col id="10">734</col>
      <col id="11">0001</col>
      <col id="12">31-Aug-2018</col>
      <col id="13">01-Aug-2016</col>
      <col id="14"/>
      <col id="15">502185304</col>
   </row>
</data>
````
