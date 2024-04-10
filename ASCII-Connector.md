See [[Example Configuration]] for more information on the ASCII Input option.

The ASCII Connector can be used for input and output.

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