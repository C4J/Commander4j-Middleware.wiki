See [[Example Configuration]] for more information on the ASCII Input option.

The ASCII Connector can be used for input and output.

## ASCII Input Configuration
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

## ASCII Output Configuration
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