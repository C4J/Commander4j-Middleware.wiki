This page is not intended to be a tutorial on XML and XSL, there are many resources online which can do that. This document is designed to illustrate how the middleware application can be used to transform an input XML document into a modified output document.

# XML Map Configuration
**config.xml**
````xml
<map id="map107" enabled="Y" description="C4J Production Declaration to B2MML S95 XML Production Declaration">
  <input id="in1" description="Read C4J Prod Dec XML">
      <type>XML</type>
      <path>./interface/input/107 (NES C4J Production Declaration)</path>
      <mask/>
      <pollingInterval>1000</pollingInterval>
      <XSLT>C4J_PRODDEC_XML_to_S95_PRODDEC_XML.xsl</XSLT>
  </input>

  <output id="out1" enabled="Y" description="Write B2MML S95 XML Prod Dec">
      <path>./interface/output/107 (NES B2MML S95 XML Production Declaration)</path>
      <type>XML</type>
      <XSLT/>
  </output>
</map>
````

# Example Input Document
````xml
<?xml version="1.0" encoding="UTF-8"?>
<message>
    <hostRef>service</hostRef>
    <messageRef>12584314</messageRef>
    <interfaceType>Production Declaration</interfaceType>
    <messageInformation>SSCC=000000000000000123</messageInformation>
    <interfaceDirection>Output</interfaceDirection>
    <messageDate>2016-08-01T14:58:16</messageDate>
    <messageData>
        <productionDeclaration>
            <SSCC>000000000000000123</SSCC>
            <processOrder>20725187</processOrder>
            <recipe>100000000028949253</recipe>
            <requiredResource>P2VK1112</requiredResource>
            <material>43170672</material>
            <description>Self Sealing Stem Bolt</description>
            <old_code/>
            <ean>07613032213848</ean>
            <variant>00</variant>
            <status>Unrestricted</status>
            <batch>6214093310</batch>
            <batchStatus>Restricted</batchStatus>
            <expiry_Mode>BATCH</expiry_Mode>
            <expiryDate>2018-08-31T00:00:00</expiryDate>
            <location>WISBECH</location>
            <name>Wisbech</name>
            <gln>0000000000123</gln>
            <plant>1234</plant>
            <warehouse>789</warehouse>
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

# Example Output Document
````xml
<?xml version="1.0" encoding="UTF-8"?><ProductionPerformance xmlns:c4j="http://www.commander4j.com">
   <ID>12584314</ID>
   <Location>
      <EquipmentID>1234</EquipmentID>
      <EquipmentElementLevel>Site</EquipmentElementLevel>
   </Location>
   <PublishedDate>2024-04-12T09:39:27</PublishedDate>
   <ProductionResponse>
      <ProductionRequestID>20725187</ProductionRequestID>
      <SegmentResponse>
         <ID>100000000028949253</ID>
         <MaterialProducedActual>
            <MaterialDefinitionID>000000000043170672</MaterialDefinitionID>
            <MaterialLotID>6214093310</MaterialLotID>
            <MaterialSubLotID>00000000000000000123</MaterialSubLotID>
            <Location>
               <EquipmentID>1234</EquipmentID>
               <EquipmentElementLevel>Site</EquipmentElementLevel>
               <Location>
                  <EquipmentID>789</EquipmentID>
                  <EquipmentElementLevel>Area</EquipmentElementLevel>
                  <Location>
                     <EquipmentID>PRO</EquipmentID>
                     <EquipmentElementLevel>storageZone</EquipmentElementLevel>
                     <Location>
                        <EquipmentID/>
                        <EquipmentElementLevel>StorageModule</EquipmentElementLevel>
                        <Location>
                           <EquipmentID>DESPATCH</EquipmentID>
                           <EquipmentElementLevel>StorageModule</EquipmentElementLevel>
                        </Location>
                     </Location>
                  </Location>
               </Location>
            </Location>
            <Quantity>
               <QuantityString>5616.000</QuantityString>
               <DataType>decimal</DataType>
               <UnitOfMeasure>EA</UnitOfMeasure>
            </Quantity>
         </MaterialProducedActual>
      </SegmentResponse>
   </ProductionResponse>
</ProductionPerformance>
````

# XSLT
**C4J_PRODDEC_XML_to_S95_PRODDEC_XML.xsl**
````xsl
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform" xmlns:xs="http://www.w3.org/2001/XMLSchema" xmlns:c4j="http://www.commander4j.com" exclude-result-prefixes="xs" version="2.0">

  <xsl:output encoding="UTF-8" indent="yes" method="xml"/>
  <xsl:strip-space elements="*"/>

  <!-- CONFIG DATA -->
  <xsl:variable name="HOSTREF">
    <xsl:value-of select="c4j:getConfigItem('config', 'HostRef')"/>
  </xsl:variable>

  <!-- Local Variables -->

  <xsl:variable name="DATENOW" select="current-dateTime()"/>
  <xsl:variable name="MESSAGEDATE" select="format-dateTime($DATENOW, '[Y0001]-[M01]-[D01]T[H01]:[m01]:[s01]')"/>

  <xsl:template match="message">

  <ProductionPerformance>
    <ID>
      <xsl:value-of select="/message/messageRef"/>
    </ID>
  
    <Location>
      <EquipmentID>
        <xsl:value-of select="/message/messageData/productionDeclaration/plant"/>
      </EquipmentID>
      <EquipmentElementLevel>Site</EquipmentElementLevel>
    </Location>
  
    <PublishedDate>
      <xsl:value-of select="$MESSAGEDATE"/>
    </PublishedDate>
  
    <ProductionResponse>
      <ProductionRequestID>
        <xsl:value-of select="/message/messageData/productionDeclaration/processOrder"/>
      </ProductionRequestID>
      <SegmentResponse>
      <ID>
        <xsl:value-of select="/message/messageData/productionDeclaration/recipe"/>
      </ID>
      <MaterialProducedActual>
        <MaterialDefinitionID>
          <xsl:variable name="MATERIAL_SHORT1" select="/message/messageData/productionDeclaration/material"/>
          <xsl:variable name="MATERIAL_SHORT2" select="concat('00000000000000000000', $MATERIAL_SHORT1)"/>
          <xsl:variable name="STRLEN" select="string-length($MATERIAL_SHORT2)"/>
          <xsl:variable name="MATERIAL_LONG" select="substring($MATERIAL_SHORT2, $STRLEN - 18 + 1, 18)"/>
          <xsl:value-of select="$MATERIAL_LONG"/>
        </MaterialDefinitionID>
        
        <MaterialLotID>
          <xsl:value-of select="/message/messageData/productionDeclaration/batch"/>
        </MaterialLotID>
        
        <MaterialSubLotID>00<xsl:value-of select="/message/messageData/productionDeclaration/SSCC"/></MaterialSubLotID>
        
        <Location>
          <EquipmentID>
            <xsl:value-of select="/message/messageData/productionDeclaration/plant"/>
          </EquipmentID>
          <EquipmentElementLevel>Site</EquipmentElementLevel>
          <Location>
            <EquipmentID>
              <xsl:value-of select="/message/messageData/productionDeclaration/warehouse"/>
            </EquipmentID>
            <EquipmentElementLevel>Area</EquipmentElementLevel>
            <Location>
              <EquipmentID>
                <xsl:value-of select="/message/messageData/productionDeclaration/storageType"/>
              </EquipmentID>
              <EquipmentElementLevel>storageZone</EquipmentElementLevel>
              <Location>
                <EquipmentID>
                  <xsl:value-of select="/message/messageData/productionDeclaration/storageSection"/>
                </EquipmentID>
                <EquipmentElementLevel>StorageModule</EquipmentElementLevel>
                <Location>
                  <EquipmentID>
                    <xsl:value-of select="/message/messageData/productionDeclaration/storageBin"/>
                  </EquipmentID>
                  <EquipmentElementLevel>StorageModule</EquipmentElementLevel>
                </Location>
              </Location>
            </Location>
          </Location>
        </Location>
        <Quantity>
          <QuantityString>
            <xsl:value-of select="/message/messageData/productionDeclaration/productionQuantity"/>
          </QuantityString>
          <DataType>decimal</DataType>
          <UnitOfMeasure>
            <xsl:value-of select="/message/messageData/productionDeclaration/productionUOM"/>
          </UnitOfMeasure>
        </Quantity>
        </MaterialProducedActual>
        </SegmentResponse>
    </ProductionResponse>
  
  </ProductionPerformance>
    
  </xsl:template>

  <!-- ================
        FUNCTION get config data 
        ================ -->

  <xsl:function name="c4j:getConfigItem">
    <xsl:param name="type"/>
    <xsl:param name="string1"/>

    <xsl:variable name="item_info" select="document('configData.xml')/lookup"/>

    <xsl:value-of select="$item_info/item[@type = $type][@id = $string1]/value"/>

  </xsl:function>

  <!-- ================
        FUNCTION get reference data 
        ================ -->

  <xsl:function name="c4j:getReferenceItem">
    <xsl:param name="type"/>
    <xsl:param name="string1"/>

    <xsl:variable name="item_info" select="document('referenceData.xml')/lookup"/>

    <xsl:value-of select="$item_info/item[@type = $type][@id = $string1]/value"/>

  </xsl:function>

</xsl:stylesheet>

````
