# Alan's original how-to email

------- Forwarded Message

From: flaps@cs.toronto.edu (Alan J Rosenthal)
To: 
Subject: shibboleth registration
Date: Fri, 14 Jul 2017 16:12:38 -0400

Here's some data about shibboleth at U of T, edited in a way which hopefully
enhances its coherence, but please ask as needed.  You can only work on
this after you get https working.  I can help you with that on Tuesday
if needed, assuming that you get moved to the other network in time,
which ought to happen.

What I said about public key cryptography and key-pairs -- it's all over
the place.  It's in SSL and it's in Shibboleth -- we have a related public
and private key, forming a keypair, generated together.

In the below, change "www.cdf.toronto.edu" to "landy.cs.toronto.edu", of
course.

For CDF there was some trouble with the user ID "_shibd" -- the "apt-get
install" created it, then our normal account syncing stuff wiped it out.
This shouldn't be a problem for you.  So where it says to chown things to
_shibd, just check that they are in fact owned by _shibd, and I think you'll
find that they are.

regards,
ajr

- --

To register for shibboleth, I did the following.  This shouldn't affect the
operation of the web server until we "a2enmod" the module.

1) apt-get install libapache2-mod-shib2

Despite the package name, this also installs the shibboleth daemon,
and creates a user name _shibd and a group name _shibd.

2)
  cd /etc/shibboleth
  mv attribute-map.xml attribute-map.xml.orig
  wget http://sites.utoronto.ca/security/projects/utorauth_metadata_verify.crt
  wget http://sites.utoronto.ca/security/projects/attribute-map-UofT-template.xml

3) Changes to /etc/shibboleth/shibboleth2.xml as listed at the bottom of
this message.  Note that https://www.cdf.toronto.edu/shibboleth is not an
actual URL; it's just some sort of unique identifier required by shibboleth.

4) Restart shibd.
        /etc/init.d/shibd stop
        /etc/init.d/shibd start
Gives an error because there's no user and group "_shibd".  This means it's
running the daemon as root.  We want to change this.  I stopped it again for
now.  When we create an appropriate user ID for it to run as, we will have to
chown sp-{key,cert}.pem to that uid (see next item), as well as I think
UToronto_SAML_Metadata* .

5) Generate our keypair for Shibboleth:

        cd /etc/shibboleth
        shib-keygen -h www.cdf.toronto.edu

This generates /etc/shibboleth/sp-{key,cert}.pem, both of which I think we
want to back up.  It also tries to chown them to _shibd.  We should chown
them later on.

6) Go to https://auth-admin.utoronto.ca/shib/app/sp-request and register it.
(Requires UTORid authentication.)
The "Entity ID" is https://www.cdf.toronto.edu/shibboleth
This is also known as the "service provider".  We need to be able to
recite this faux URL in future when asking for things.  It doesn't have
to be a valid actual URL (and isn't).

7) After they send e-mail saying that the request was completed,
restart shibd  (yes, you need to restart it after they enable you!)

8) Enable the Shibboleth module in Apache...
Landy, for you I think this would be simply "a2enmod shib"

9) Add clause in apache2/sites-available/default for shibboleth:
        <Directory "/data/www/csc/htdocs/mybb108">
            AuthType shibboleth
            ShibRequireSession On
            require valid-user
        </Directory>

also might need "ShibCompatValidUser On" somewhere, but I think you won't.

- --

$ diff shibboleth2.xml.orig shibboleth2.xml
23c23
<     <ApplicationDefaults entityID="https://sp.example.org/shibboleth"
- ---
>     <ApplicationDefaults entityID="https://www.cdf.toronto.edu/shibboleth"
43,45c43,44
<             <SSO entityID="https://idp.example.org/shibboleth"
<                  discoveryProtocol="SAMLDS" discoveryURL="https://ds.example.org/DS/WAYF">
<               SAML2 SAML1
- ---
>             <SSO entityID="https://idp.utorauth.utoronto.ca/shibboleth">
>               SAML2
80a80,89
>       <MetadataProvider type="XML"
>              url="https://sites.utoronto.ca/security/UToronto_SAML_Metadata.xml"
>              backingFilePath="/etc/shibboleth/UToronto_SAML_Metadata.xml"
>              reloadInterval="3600">
>           <MetadataFilter type="RequireValidUntil"
>              maxValidityInterval="5184000"/>
>           <MetadataFilter type="Signature" verifyName="false"
>              certificate="/etc/shibboleth/utorauth_metadata_verify.crt"/>
>       </MetadataProvider>
>
87c96
<         <AttributeExtractor type="XML" validate="true" path="attribute-map.xml"/>
- ---
>         <AttributeExtractor type="XML" validate="true" path="attribute-map-UofT-template.xml"/>
$

AKA

$ diff -c shibboleth2.xml.orig shibboleth2.xml
*** shibboleth2.xml.orig        Mon Feb 27 18:36:40 2012
- --- shibboleth2.xml     Tue Jul 23 14:14:17 2013
***************
*** 20,26 ****
      -->

      <!-- The ApplicationDefaults element is where most of Shibboleth's SAML bits are defined. -->
!     <ApplicationDefaults entityID="https://sp.example.org/shibboleth"
                           REMOTE_USER="eppn persistent-id targeted-id">

          <!--
- --- 20,26 ----
      -->

      <!-- The ApplicationDefaults element is where most of Shibboleth's SAML bits are defined. -->
!     <ApplicationDefaults entityID="https://www.cdf.toronto.edu/shibboleth"
                           REMOTE_USER="eppn persistent-id targeted-id">

          <!--
***************
*** 40,48 ****
              (Set discoveryProtocol to "WAYF" for legacy Shibboleth WAYF support.)
              You can also override entityID on /Login query string, or in RequestMap/htaccess.
              -->
!             <SSO entityID="https://idp.example.org/shibboleth"
!                  discoveryProtocol="SAMLDS" discoveryURL="https://ds.example.org/DS/WAYF">
!               SAML2 SAML1
              </SSO>

              <!-- SAML and local-only logout. -->
- --- 40,47 ----
              (Set discoveryProtocol to "WAYF" for legacy Shibboleth WAYF support.)
              You can also override entityID on /Login query string, or in RequestMap/htaccess.
              -->
!             <SSO entityID="https://idp.utorauth.utoronto.ca/shibboleth">
!               SAML2
              </SSO>

              <!-- SAML and local-only logout. -->
***************
*** 78,90 ****
          </MetadataProvider>
          -->

          <!-- Example of locally maintained metadata. -->
          <!--
          <MetadataProvider type="XML" file="partner-metadata.xml"/>
          -->

          <!-- Map to extract attributes from SAML assertions. -->
!         <AttributeExtractor type="XML" validate="true" path="attribute-map.xml"/>

          <!-- Use a SAML query if no attributes are supplied during SSO. -->
          <AttributeResolver type="Query" subjectMatch="true"/>
- --- 77,99 ----
          </MetadataProvider>
          -->

+       <MetadataProvider type="XML"
+              url="https://sites.utoronto.ca/security/UToronto_SAML_Metadata.xml"
+              backingFilePath="/etc/shibboleth/UToronto_SAML_Metadata.xml"
+              reloadInterval="3600">
+           <MetadataFilter type="RequireValidUntil"
+              maxValidityInterval="5184000"/>
+           <MetadataFilter type="Signature" verifyName="false"
+              certificate="/etc/shibboleth/utorauth_metadata_verify.crt"/>
+       </MetadataProvider>
+
          <!-- Example of locally maintained metadata. -->
          <!--
          <MetadataProvider type="XML" file="partner-metadata.xml"/>
          -->

          <!-- Map to extract attributes from SAML assertions. -->
!         <AttributeExtractor type="XML" validate="true" path="attribute-map-UofT-template.xml"/>

          <!-- Use a SAML query if no attributes are supplied during SSO. -->
          <AttributeResolver type="Query" subjectMatch="true"/>
$

------- End of Forwarded Message