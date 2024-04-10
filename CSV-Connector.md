
# CSV Input Configuration
````xml 
   <map id="map403" enabled="Y" description="GEN Comma Separated Variables">
        <input id="in1" description="Read GEN Comma Separated Variables">
            <type>CSV</type>
            <path>./interface/input/403 (GEN Comma Separated Variables)</path>
            <mask/>
            <pollingInterval>1000</pollingInterval>
            <XSLT>CSV_to_XML_Example.xsl</XSLT>
            <optionDelimeter>^</optionDelimeter>
            <csvOptions>separator=,^quote="</csvOptions>
        </input>

        <output id="out1" enabled="Y" description="Write XML Example">
            <path>./interface/output/403 (GEN XML)</path>
            <type>XML</type>
            <XSLT/>
        </output>
    </map>
````

# CSV Output Configuration
````xml 
   <map id="map403" enabled="Y" description="GEN Comma Separated Variables">
        <input id="in1" description="Read GEN Comma Separated Variables">
            <type>CSV</type>
            <path>./interface/input/403 (GEN Comma Separated Variables)</path>
            <mask/>
            <pollingInterval>1000</pollingInterval>
            <XSLT>CSV_to_XML_Example.xsl</XSLT>
            <optionDelimeter>^</optionDelimeter>
            <csvOptions>separator=,^quote="</csvOptions>
        </input>

        <output id="out1" enabled="Y" description="Write XML Example">
            <path>./interface/output/403 (GEN XML)</path>
            <type>XML</type>
            <XSLT/>
        </output>
    </map>
````