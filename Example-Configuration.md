
````
<?xml version="1.0" encoding="UTF-8"?>
<config description="c4jMiddleware Example">

    <logPath/>
    <XSLTPath/>
    <logArchiveRetentionDays>3</logArchiveRetentionDays>
    <retryOpenFileCount>3</retryOpenFileCount>
    <retryOpenFileDelay>1000</retryOpenFileDelay>
    <enableEmailNotifications>true</enableEmailNotifications>
    <statusReportTime>09:00:00</statusReportTime>
    
    <map id="demo01" enabled="Y" description="GEN ASCII File Fixed Column to XML">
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

</config>

````
