The Middleware uses XSLT extensively to transform XML into different formats. The XSL language has a number of built in function which are documented here [XSLT Functions](https://www.w3schools.com/xml/xsl_functions.asp).

The Middeware uses a Java Library from [Saxonica](https://www.saxonica.com/download/java.xml). This application uses the Saxon-HE version of the library.

If you look at the example XSL below you may notice the line 
`xmlns:c4j_XSLT_Ext="http://com.commander4j.Transformation"`.
This enables the SAXON library to invoke some pre-defined extension functions which are included in the c4jMiddleware.jar file.

Some of the functions are used in the example below.

`<xsl:value-of select="c4j_XSLT_Ext:removeCommas(description)"/>`

`<xsl:value-of select="c4j_XSLT_Ext:formatDate(productionDate, 'yyyy-MM-dd''T''HH:mm:ss', 'ddMMyy')"/>`

`<xsl:value-of select="c4j_XSLT_Ext:subString($sscc, 8, 9)"/>`

A list of these extension functions is to be found below.

### ISO_Date_to_date_DDMMYYYY
This function takes a date (string) in the format YYYY-MM-DD HH:MM:SS and converts it into the format DDMMYYYY

````xml   
<!--Function ISO_Date_to_date_DDMMYYYY(string)-->
<input>2016-08-01T14:58:03</input>
<output>01082016</output> 
```` 

### ISO_Date_to_date_DD_MM_YYYY_HH_MM_SS
This function takes a date (string) in the format YYYY-MM-DD HH:MM:SS and converts it into the format DD-MM-YYYY HH:MM:SS

````xml   
<!--Function ISO_Date_to_date_DD_MM_YYYY_HH_MM_SS(string)-->
<input>2016-08-01T14:58:03</input>
<output>01-08-2016 14:58:03</output>
````

### ISO_Date_to_date_MMYYYY
This function takes a date (string) in the format YYYY-MM-DD HH:MM:SS and converts it into the format MMYYYY

````xml  
<!--Function ISO_Date_to_date_MMYYYY(string)-->
<input>2016-08-01T14:58:03</input>
<output>082016</output>
````
### concat
This function takes two strings as parameters and returns a single result string of the two inputs combined.

````xml  
<!--Function concat(string,string)-->
<input1>43170672</input1>
<input2>6214093310</input2>
<output>431706726214093310</output>
````

### date_DD_MMM_YY_to_ISO_Date
### date_DD_MM_YY_HH_MM_SS_to_ISO_Date
### date_DDMMYYYY_to_ISO_Date
### formatDate
### getISODateTimeFilenameString
### getISODateTimeString
### nvl
### padEAN
### padStringLeft
### padStringRight
### padVariant
### removeCommas
### removeLeadingZeros
### removeSpaces
### subString
### trim

# XSLT Function Demo
**Map14_XML_Functions.xsl**
````xml
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform" 
  xmlns:xs="http://www.w3.org/2001/XMLSchema"
  xmlns:c4j="http://www.commander4j.com"
  xmlns:c4j_XSLT_Ext="http://com.commander4j.Transformation"
  exclude-result-prefixes="xs c4j c4j_XSLT_Ext"  version="2.0">

  <xsl:output encoding="UTF-8" indent="yes" method="xml"/>
  <xsl:strip-space elements="*"/>

  <xsl:variable name="sscc" select="/message/SSCC"/>
  <xsl:variable name="material" select="/message/material"/>
  <xsl:variable name="batch" select="/message/batch"/>
  <xsl:variable name="productionDate" select="/message/productionDate"/>

  <xsl:template match="message">

    <function_demo>
      
      <xsl:text>&#xA;</xsl:text>
      <xsl:comment>Function substring(string,start,length)</xsl:comment>
      <xsl:text>&#xA;</xsl:text>
      
      <input><xsl:value-of select="SSCC"/></input>
      <output><xsl:value-of select="c4j_XSLT_Ext:subString($sscc, 8, 9)"/></output>
      
      <xsl:text>&#xA;</xsl:text>
      <xsl:comment>Function removeLeadingZeros(string)</xsl:comment>
      <xsl:text>&#xA;</xsl:text>
      
      <input><xsl:value-of select="processOrder"/></input>
      <output><xsl:value-of select="c4j_XSLT_Ext:removeLeadingZeros(processOrder)"/></output>
  
      <xsl:text>&#xA;</xsl:text>
      <xsl:comment>Function formatDate(string,string,string)</xsl:comment>
      <xsl:text>&#xA;</xsl:text>
      
      <input><xsl:value-of select="$productionDate"/></input>
      <output><xsl:value-of select="c4j_XSLT_Ext:formatDate($productionDate, 'yyyy-MM-dd''T''HH:mm:ss', 'ddMMyy')"/></output>
      
      <xsl:text>&#xA;</xsl:text>
      <xsl:comment>Function ISO_Date_to_date_MMYYYY(string)</xsl:comment>
      <xsl:text>&#xA;</xsl:text>
      <input><xsl:value-of select="$productionDate"/></input>     
      <output><xsl:value-of select="c4j_XSLT_Ext:ISO_Date_to_date_MMYYYY($productionDate)"/></output>
      
      <xsl:text>&#xA;</xsl:text>
      <xsl:comment>Function ISO_Date_to_date_DD_MM_YYYY_HH_MM_SS(string)</xsl:comment>
      <xsl:text>&#xA;</xsl:text>
      <input><xsl:value-of select="$productionDate"/></input>
      <output><xsl:value-of select="c4j_XSLT_Ext:ISO_Date_to_date_DD_MM_YYYY_HH_MM_SS($productionDate)"/></output>
      
      <xsl:text>&#xA;</xsl:text>
      <xsl:comment>Function ISO_Date_to_date_DDMMYYYY(string)</xsl:comment>
      <xsl:text>&#xA;</xsl:text>
      <input><xsl:value-of select="$productionDate"/></input>
      <output><xsl:value-of select="c4j_XSLT_Ext:ISO_Date_to_date_DDMMYYYY($productionDate)"/></output>

      <xsl:text>&#xA;</xsl:text>
      <xsl:comment>Function removeCommas(string)</xsl:comment>
      <xsl:text>&#xA;</xsl:text>
      <input><xsl:value-of select="group1"/></input>
      <output><xsl:value-of select="c4j_XSLT_Ext:removeCommas(group1)"/></output>
      
      <xsl:text>&#xA;</xsl:text>
      <xsl:comment>Function removeSpaces(string)</xsl:comment>
      <xsl:text>&#xA;</xsl:text>
      <input><xsl:value-of select="group2"/></input>
      <output><xsl:value-of select="c4j_XSLT_Ext:removeSpaces(group2)"/></output>
      
      <xsl:text>&#xA;</xsl:text>
      <xsl:comment>Function trim(string)</xsl:comment>
      <xsl:text>&#xA;</xsl:text>
      <input><xsl:value-of select="storageSection"/></input>
      <output><xsl:value-of select="c4j_XSLT_Ext:trim(storageSection)"/></output>
      
      <xsl:text>&#xA;</xsl:text>
      <xsl:comment>Function padVariant(string)</xsl:comment>
      <xsl:text>&#xA;</xsl:text>
      <storageSection>:<xsl:value-of select="storageSection"/>:</storageSection>
      <input><xsl:value-of select="variant"/></input>
      <output><xsl:value-of select="c4j_XSLT_Ext:padVariant(variant)"/></output>
  
      <xsl:text>&#xA;</xsl:text>
      <xsl:comment>Function padEAN(string)</xsl:comment>
      <xsl:text>&#xA;</xsl:text>  
      <input><xsl:value-of select="ean"/></input>
      <output><xsl:value-of select="c4j_XSLT_Ext:padEAN(ean)"/></output>
      
      <xsl:text>&#xA;</xsl:text>
      <xsl:comment>Function padStringLeft(string,integer,character)</xsl:comment>
      <xsl:text>&#xA;</xsl:text>
      <input><xsl:value-of select="plant"/></input>
      <output><xsl:value-of select="c4j_XSLT_Ext:padStringLeft(plant,10,'X')"/></output>
      
      <xsl:text>&#xA;</xsl:text>
      <xsl:comment>Function padStringRight(string,integer,character)</xsl:comment>
      <xsl:text>&#xA;</xsl:text>  
      <input><xsl:value-of select="plant"/></input>
      <output><xsl:value-of select="c4j_XSLT_Ext:padStringRight(plant,10,'X')"/></output>

      <xsl:text>&#xA;</xsl:text>
      <xsl:comment>Function getISODateTimeString()</xsl:comment>
      <xsl:text>&#xA;</xsl:text>
      <output><xsl:value-of select="c4j_XSLT_Ext:getISODateTimeString()" /></output>
      
      <xsl:text>&#xA;</xsl:text>
      <xsl:comment>Function getISODateTimeFilenameString()</xsl:comment>
      <xsl:text>&#xA;</xsl:text>
      <output><xsl:value-of select="c4j_XSLT_Ext:getISODateTimeFilenameString()" /></output>
      
      <xsl:text>&#xA;</xsl:text>
      <xsl:comment>Function date_DDMMYYYY_to_ISO_Date(string)</xsl:comment>
      <xsl:text>&#xA;</xsl:text>
      <input><xsl:value-of select="shortdate1" /></input>
      <output><xsl:value-of select="c4j_XSLT_Ext:date_DDMMYYYY_to_ISO_Date(shortdate1)" /></output>
      
      <xsl:text>&#xA;</xsl:text>
      <xsl:comment>Function date_DD_MM_YY_HH_MM_SS_to_ISO_Date(string)</xsl:comment>
      <xsl:text>&#xA;</xsl:text>
      <input><xsl:value-of select="shortdate2" /></input>
      <output><xsl:value-of select="c4j_XSLT_Ext:date_DD_MM_YY_HH_MM_SS_to_ISO_Date(shortdate2)" /></output>
      
      <xsl:text>&#xA;</xsl:text>
      <xsl:comment>Function date_DD_MMM_YY_to_ISO_Date(string)</xsl:comment>
      <xsl:text>&#xA;</xsl:text>
      <input><xsl:value-of select="shortdate3" /></input>
      <output><xsl:value-of select="c4j_XSLT_Ext:date_DD_MMM_YY_to_ISO_Date(shortdate3)" /></output>
      
      <xsl:text>&#xA;</xsl:text>
      <xsl:comment>Function concat(string,string)</xsl:comment>
      <xsl:text>&#xA;</xsl:text>
      <input1><xsl:value-of select="$material" /></input1>
      <input2><xsl:value-of select="$batch" /></input2>
      <output><xsl:value-of select="c4j_XSLT_Ext:concat($material,$batch)"/></output>
      
    </function_demo>
    
  </xsl:template>
</xsl:stylesheet>
````

# XML Sample Input
````xml
<?xml version="1.0" encoding="UTF-8"?>
<message>
    <SSCC>000000000000000123</SSCC>
    <processOrder>00020725187</processOrder>
    <productionDate>2016-08-01T14:58:03</productionDate>
    <recipe>000000000028949253</recipe>
    <requiredResource>P2VK1112</requiredResource>
    <material>43170672</material>
    <description>Reverse Ratcheting Router, Large</description>
    <group1>001,002,003</group1>
    <group2>AAA BBB CCC</group2>
    <old_code>C</old_code>
    <ean>7613032213848</ean>
    <variant>0</variant>
    <status>Unrestricted</status>
    <batch>6214093310</batch>
    <batchStatus>Restricted</batchStatus>
    <expiry_Mode>BATCH</expiry_Mode>
    <expiryDate>2018-08-31T00:00:00</expiryDate>
    <location>EARTH</location>
    <name>Earth</name>
    <gln>5000161800292</gln>
    <plant>1234</plant>
    <warehouse>678</warehouse>
    <shortdate1>17042024</shortdate1>
    <shortdate2>14-04-24 16:57:34</shortdate2>
    <shortdate3>14-APR-24</shortdate3>
    <storageLocation>0001</storageLocation>
    <storageSection>999   </storageSection>
    <storageBin>DESPATCH</storageBin>
    <storageType>PRO</storageType>
    <productionQuantity>5616.000</productionQuantity>
    <productionUOM>EA</productionUOM>
    <confirmed>Y</confirmed>
</message>
````

# XML Sample Output
````xml
<?xml version="1.0" encoding="UTF-8"?>
<function_demo>
<!--Function substring(string,start,length)-->
   <input>000000000000000123</input>
   <output>000000012</output>
   <!--Function removeLeadingZeros(string)-->
   <input>00020725187</input>
   <output>20725187</output>
   <!--Function formatDate(string,string,string)-->
   <input>2016-08-01T14:58:03</input>
   <output>010816</output>
   <!--Function ISO_Date_to_date_MMYYYY(string)-->
   <input>2016-08-01T14:58:03</input>
   <output>082016</output>
   <!--Function ISO_Date_to_date_DD_MM_YYYY_HH_MM_SS(string)-->
   <input>2016-08-01T14:58:03</input>
   <output>01-08-2016 14:58:03</output>
   <!--Function ISO_Date_to_date_DDMMYYYY(string)-->
   <input>2016-08-01T14:58:03</input>
   <output>01082016</output>
   <!--Function removeCommas(string)-->
   <input>001,002,003</input>
   <output>001 002 003</output>
   <!--Function removeSpaces(string)-->
   <input>AAA BBB CCC</input>
   <output>AAABBBCCC</output>
   <!--Function trim(string)-->
   <input>999   </input>
   <output>999</output>
   <!--Function padVariant(string)-->
   <storageSection>:999   :</storageSection>
   <input>0</input>
   <output>00</output>
   <!--Function padEAN(string)-->
   <input>7613032213848</input>
   <output>07613032213848</output>
   <!--Function padStringLeft(string,integer,character)-->
   <input>1234</input>
   <output>XXXXXX1234</output>
   <!--Function padStringRight(string,integer,character)-->
   <input>1234</input>
   <output>1234XXXXXX</output>
   <!--Function getISODateTimeString()-->
   <output>2024-04-17T18:32:31</output>
   <!--Function getISODateTimeFilenameString()-->
   <output>2024_04_17_18_32_31</output>
   <!--Function date_DDMMYYYY_to_ISO_Date(string)-->
   <input>17042024</input>
   <output>2024-04-17T00:00:00</output>
   <!--Function date_DD_MM_YY_HH_MM_SS_to_ISO_Date(string)-->
   <input>14-04-24 16:57:34</input>
   <output>2024-04-14 16:57:34</output>
   <!--Function date_DD_MMM_YY_to_ISO_Date(string)-->
   <input>14-APR-24</input>
   <output>2024-04-14T00:00:00</output>
   <!--Function concat(string,string)-->
   <input1>43170672</input1>
   <input2>6214093310</input2>
   <output>431706726214093310</output>
</function_demo>
````