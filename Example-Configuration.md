The middlware application is predominatly a backgroud service which does not have a user interface. You can run the application and see a status display showing the names of the maps and the number of messages processed - but the actual configuration is done via xml and xsl files.

This page will show the basic set of files required to perform a simple message transformation. In this example we will take a flat ascii text file and parse it so that 2 of the columns of date are combined and put into an xml document.

The config.xml file shown below is found in the <install folder>/xml folder. This example contains only 1 map (transformation) but there is no limit and you can configure a single instance of the program to perform multiple operations which run concurrenly in different background tasks (threads).

Although this example converts from plain text to xml there are many other options which will be covered elsewhere in the wiki.

# Configuration
**config.xml**
````xml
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
            <path>./interface/input/demo01 (GEN ASCII File Fixed Column)</path>
            <mask/>
            <inputPattern>1-4,18-21</inputPattern>
            <pollingInterval>1000</pollingInterval>
            <XSLT>ASCII_to_XML_Example.xsl</XSLT>
        </input>

        <output id="out1" enabled="Y" description="Write XML">
            <path>./interface/output/demo01 (GEN XML)</path>
            <type>XML</type>
            <XSLT/>
        </output>
    </map>

</config>
````

## Header
| Element | Value | Description |
| - |- | :- |
| logpath | Blank or Path | Specifies where log files are saved - leave blank for default. |
| XSLTPath | Blank or Path | Specified where XSTL (Style Sheets) used for xml transformations are located. |
| logArchiveRetentionDays | nnn | Number of days to keep log files before automatically deleting them. |
| retryOpenFileCount | nnn | How many times should the program attempt to gain exclusive access to a file before returning an error. |
| retryOpenFileDelay | nnn (milliseconds) | How long to wait before retrying a file operation. |
| enableEmailNotifications | true or false | Enable or disable email notifications. |

## Map
| Element | Value | Description |
| - |- | :- |
| map id | Blank or Path | Specifies where log files are saved - leave blank for default. |
| map enabled | Blank or Path | Specified where XSTL (Style Sheets) used for xml transformations are located. |
| map description | nnn | Number of days to keep log files before automatically deleting them. |
| retryOpenFileCount | nnn | How many times should the program attempt to gain exclusive access to a file before returning an error. |
| retryOpenFileDelay | nnn (milliseconds) | How long to wait before retrying a file operation. |
| enableEmailNotifications | true or false | Enable or disable email notifications. |

### Input
| Element | Value | Description |
| - |- | :- |
| map id | Blank or Path | Specifies where log files are saved - leave blank for default. |
| map enabled | Blank or Path | Specified where XSTL (Style Sheets) used for xml transformations are located. |
| map description | nnn | Number of days to keep log files before automatically deleting them. |
| retryOpenFileCount | nnn | How many times should the program attempt to gain exclusive access to a file before returning an error. |
| retryOpenFileDelay | nnn (milliseconds) | How long to wait before retrying a file operation. |
| enableEmailNotifications | true or false | Enable or disable email notifications. |

### Output
| Element | Value | Description |
| - |- | :- |
| map id | Blank or Path | Specifies where log files are saved - leave blank for default. |
| map enabled | Blank or Path | Specified where XSTL (Style Sheets) used for xml transformations are located. |
| map description | nnn | Number of days to keep log files before automatically deleting them. |
| retryOpenFileCount | nnn | How many times should the program attempt to gain exclusive access to a file before returning an error. |
| retryOpenFileDelay | nnn (milliseconds) | How long to wait before retrying a file operation. |
| enableEmailNotifications | true or false | Enable or disable email notifications. |

# Style Sheet
**ASCII_to_XML_Example.xsl**
````xsl
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
    xmlns:xs="http://www.w3.org/2001/XMLSchema"
    
    exclude-result-prefixes="xs"
    version="2.0">
    
    <xsl:output encoding="UTF-8" indent='yes' method="xml" />
 
    <xsl:template match='data'>
        <test>
            <xsl:apply-templates select="row"/>
        </test>

    </xsl:template>
    
    <xsl:template match='row'>

            <barcode><xsl:value-of select='col[1]'/>-<xsl:value-of select='col[2]'/></barcode>
        
    </xsl:template>
        
</xsl:stylesheet>
````

# Email
**email.xml**
````xml
<?xml version="1.0" encoding="UTF-8"?>
<emailSettings>

    <!-- The section called "configuration" is always the active one - rename as appropriate-->

    <!-- Google gmail Example -->
    
    <configuration>
        <property name="mail.smtp.auth" value="true"/>
        <property name="mail.smtp.starttls.enable" value="true"/>
        <property name="mail.smtp.host" value="smtp.gmail.com"/>
        <property name="mail.smtp.socketFactory.port" value="465"/>
        <property name="mail.smtp.user" value="email@gmail.com"/>
        <property name="mail.smtp.password" value="password"/>
        <property name="mail.smtp.socketFactory.class" value="javax.net.ssl.SSLSocketFactory"/>
        <property name="mail.smtp.auth" value="true"/>
        <property name="mail.smtp.port" value="465"/>
        <property name="mail.smtp.from" value="email@gmail.com"/>
        <property name="mail.debug" value="true"/>
    </configuration1>

    <!-- Distribution Lists are referred to within message mapping Config.xml -->

    <distributionList id="Monitor" enabled="Y" maxFrequencyMins="5">
        <toAddressList>dummy1@gmail.com,dummy2@gmail.com</toAddressList>
    </distributionList>

    <distributionList id="Error" enabled="Y" maxFrequencyMins="5">
        <toAddressList>dummy1@gmail.com,dummy2@gmail.com</toAddressList>
    </distributionList>

    <distributionList id="Excel" enabled="Y" maxFrequencyMins="5">
        <toAddressList>dummy1@gmail.com,dummy2@gmail.com</toAddressList>
    </distributionList>

    <distributionList id="PDF" enabled="Y" maxFrequencyMins="0" description="Email PDF">
        <toAddressList>dummy1@gmail.com,dummy2@gmail.com</toAddressList>
    </distributionList>

</emailSettings>
````
# Example Input File
````text
1232     ABCB    5676    EFGF
1233     ABCC    5677    EFGG
1234     ABCD    5678    EFGH
1235     ABCE    5679    EFGI
1236     ABCF    5680    EFGJ
1237     ABCG    5681    EFGK
1238     ABCH    5682    EFGL
1239     ABCI    5683    EFGM
1240     ABCJ    5684    EFGN
1241     ABCK    5685    EFGO
````

# Example Output File
````xml
<?xml version="1.0" encoding="UTF-8"?>
<test>
   <barcode>1232-5676</barcode>
   <barcode>1233-5677</barcode>
   <barcode>1234-5678</barcode>
   <barcode>1235-5679</barcode>
   <barcode>1236-5680</barcode>
   <barcode>1237-5681</barcode>
   <barcode>1238-5682</barcode>
   <barcode>1239-5683</barcode>
   <barcode>1240-5684</barcode>
   <barcode>1241-5685</barcode>
</test>
````
