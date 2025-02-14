# Document History 

| **Version** | **Initials** | **Changes** | **Date**   |
|:------------|:-------------|:-------------|:-----------|
| 0.1         | CHG          | First draft  | 11.06.2024 |
| 0.2         | CHG          | Second draft | 30.08.2024 |
| 0.2.1     | CHG          | Fixed typos and shortcomings | 11.11.2024 |
| 0.2.2     | CHG          | Expanded 'Subject' section | 14.11.2024 |

# Introduction
This token profile is based on the European [eHDSI-SAML] and defines format and processing rules for SAML assertions used in cross-border access to services within the Danish healthcare sector. The [eHDSI-SAML] specification defines three different kinds of tokens: An *HP Identity Assertion* (where HP stands for Healthcare Professional), a *Treatment Relationship Confirmation Assertion* (TRC) and a *Next of Kin Identity Assertion*. Attribute values for tokens adhering to this token profile are based on attributes from the HP and TRC assertions.

![image](https://github.com/Sundhedsdatastyrelsen/epps-bootstrap-poc/assets/80597629/0c91ea24-1c14-4ae0-9b5a-70407eed1642)

The above example figure illustrates the intended use of the eHDSI IDWS XUA Token Profile. Thus the profile governs:

1)  Bootstrap tokens issued by the Danish National Contact Point (NCP) - which are to be exchanged at a Security Token Server (STS)
2)  IDWS XUA identity tokens issued by an STS - which give access to an actual service (WSP)

Both type of tokens feature the same set of attributes and are subject to the same processing rules, but differ in audience.

# Generic SAML assertion structure

## Subject

The `NameID` field (including its `Format` attribute) MUST be preserved as issued by the European country's NCP to ensure backward-traceability. Thus, the `NameID` field value MAY be used by services as unique user identifier (at least for the given country B). 

The following `NameID Format` values are allowed in [eHDSI-SAML] and are thus employed in this profile:

| NameID Format |
|:---|
|urn:oasis:names:tc:SAML:1.1:nameid-format:unspecified|
|urn:oasis:names:tc:SAML:1.1:nameid-format:X509SubjectName|
|urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress|

In order to be compliant with [IDWS-XUA] assertions adhering to this profile MUST be issued with `holder-of-key` semantics (where [eHDSI-SAML] is based on a `sender-vouches` approach). Thus the `SubjectConfirmation` field MUST contain the X509Certificate to which the assertion is cryptographically bound.

## Audience restriction

Tokens MUST be audience restricted: 

1) Bootstrap tokens MUST be audience restricted to the STS where they can be exchanged
2) IDWS XUA identity tokens MUST be audience restricted to the actual service (or family of services) they give access to

# SAML attributes

The following attributes are employed in this profile.

| **Friendly Name** | **Name** | **Mandatory** |
|:----|:----|:--:|
| XSPA Subject | urn:oasis:names:tc:xspa:1.0:subject:subject-id | Yes |
| XSPA Role | urn:oasis:names:tc:xacml:2.0:subject:role | Yes |
| XSPA permissions | urn:oasis:names:tc:xspa:1.0:subject:hl7:permission | No |
| EHDSI OnBehalfOf | urn:ehdsi:names:subject:on-behalf-of | No |
| XSPA Organization | urn:oasis:names:tc:xspa:1.0:subject:organization | No |
| XSPA Organization Id | urn:oasis:names:tc:xspa:1.0:subject:organization-id | Yes |
| EHDSI Healthcare Facility Type | urn:ehdsi:names:subject:healthcare-facility-type | Yes |
| XSPA Purpose of Use | urn:oasis:names:tc:xspa:1.0:subject:purposeofuse | Yes |
| XSPA Locality | urn:oasis:names:tc:xspa:1.0:environment:locality | Yes |
| XUA Patient Id | urn:oasis:names:tc:xacml:2.0:resource:resource-id | Yes |
| NSIS AssuranceLevel | htt</area>ps://data.gov.dk/concept/core/nsis/loa | Yes\* |
| NIST AssuranceLevel | dk:gov:saml:attribute:AssuranceLevel | Yes\* |
| IDWS XUA SpecVersion | urn:dk:healthcare:saml:SpecVersion | Yes |
| IDWS XUA IssuancePolicy | urn:dk:healthcare:saml:IssuancePolicy | Yes |
| EHDSI Country of Treatment | urn:dk:healthcare:saml:CountryOfTreatment | Yes |

\* Either an NSIS AssuranceLevel or an NIST AssuranceLevel must be included, but not both.

## Attribute descriptions

**XSPA Subject (Mandatory)**

The name of the healthcare professional treating the patient as a string-value.

*Source:* HP assertion from NCP-B

*Suggested usage:* Logging (also to MinLog)

Example:
```
<saml:Attribute FriendlyName="XSPA Subject" Name="urn:oasis:names:tc:xspa:1.0:subject:subject-id">
  <saml:AttributeValue>Alfonso Gonzalez</saml:AttributeValue>
</saml:Attribute>
```

**XSPA Role (Mandatory)**

The role of the healthcare professional treating the patient encoded as specified in [https://profiles.ihe.net/ITI/TF/Volume2/ITI-40.html#3.40.4.1.2.1](https://profiles.ihe.net/ITI/TF/Volume2/ITI-40.html#3.40.4.1.2.1), where `xsi:type` MUST be set to `CE`, `codeSystem` MUST be set to `2.16.840.1.113883.2.9.6.2.7` (ISCO version 08), `codeSystemName` MUST be set to `ISCO` and `code` MUST be set to one of following values (`displayName` MAY be included and if so MUST match to the corresponding `code`): 

| **Code** | **Display Name** | _Possible mapping to Danish education code(s) (informative)_ |
|:----|:----|:----|
|221| Medical Doctors| 7170 ('Læge')|
|2221| Nursing professionals| 5166 ('Sygeplejerske')|
|2222| Midwifery professionals| 5175 ('Jordemoder')| 
|2262| Pharmacists| ? |
|3213| Pharmaceutical technicians and assistants| ? |
|2261| Dentists| 5433 ('Tandlæge')|
|2264| Physiotherapists| 5151 ('Fysioterapeut')|
|2265| Dieticians and nutritionists| 5451 ('Klinisk diætist')|
|2266| Audiologists and speech therapists| ? |
|2267| Optometrists and ophthalmic opticians| 5176 ('Optometrist') and 4498 ('Optiker')|
|3211| Medical imaging and therapeutic equipment technicians| 5158 ('Radiograf')|
|2269| Health professionals not elsewhere classified| ? |
|44| Other Clerical Support Workers| ? |

*Source:* HP assertion from NCP-B

*Suggested usage:* Access control

Example:
```
<saml:Attribute FriendlyName="XSPA Role" Name="urn:oasis:names:tc:xacml:2.0:subject:role">
  <saml:AttributeValue>
    <Role xmlns="urn:hl7-org:v3" xsi:type=”CE” code="2221" codeSystem="2.16.840.1.113883.2.9.6.2.7" codeSystemName="ISCO" displayName="Nursing professionals"/>
  </saml:AttributeValue>
</saml:Attribute>
```

**XSPA permissions (Optional)**

En optional list of additional permissions given to the user by the European country of treatment that complement the user's structural `XSPA Role`. Service providers MAY choose to grant the user access based on these additional permissions in cases where access would not be granted through the structural role in itself.

The permission list MUST be encoded as a multi-value SAML attribute, where each value is of the form `urn:oasis:names:tc:xspa:1.0:subject:hl7:permission:<permission>`, where `<permission>` MUST be one of the following permission codes from [HL7's Role-Based Access Control Healthcare Permission Catalog](https://confluence.hl7.org/download/attachments/104571102/HL7_V3_RBAC_R2_2010FEB.pdf?version=1&modificationDate=1614486392113&api=v2):

|Permission code|Description|
|:-------|:------|
|POE-006| Change/Discontinue/Refill Outpatient Prescription Order|
|PRD-003| Review Medical History|
|PRD-004| Review Existing Orders|
|PRD-005| Review Vital Signs/Patient Measurements|
|PRD-006| Patient Identification and Lookup|
|PRD-010| Review Patient Medications|
|PRD-016| Review Problem List|
|PPD-032| New Consents and Authorizations|
|PPD-033| Edit/Addend/Sign Consents and Authorizations|
|PPD-046| Record Medication Administration Record|

*Source:* HP assertion from NCP-B

*Suggested usage:* Access control. 

Example:
```
<saml:Attribute FriendlyName="Hl7 Permissions" Name="urn:oasis:names:tc:xspa:1.0:subject:hl7:permission">
  <saml:AttributeValue>urn:oasis:names:tc:xspa:1.0:subject:hl7:permission:PRD-004</saml:AttributeValue>
  <saml:AttributeValue>urn:oasis:names:tc:xspa:1.0:subject:hl7:permission:PRD-010</saml:AttributeValue>
</saml:Attribute>
```

**EHDSI OnBehalfOf (Optional)**

En optional indication that the user is acting on behalf of another user expressed through the other/delegating user's structural role. MUST be encoded as specified for `XSPA Role`. Beware that no other form of identification of the delegating user is provided. Service providers MAY choose to ignore this attribute.

*Source:* HP assertion from NCP-B

*Suggested usage:* Access control 

Example:
```
<saml:Attribute FriendlyName="EHDSI OnBehalfOf" Name="urn:ehdsi:names:subject:on-behalf-of">
  <saml:AttributeValue>
    <Role xmlns="urn:hl7-org:v3" xsi:type=”CE” code="221" codeSystem="2.16.840.1.113883.2.9.6.2.7" codeSystemName="ISCO" displayName="Medical Doctors"/>
  </saml:AttributeValue>
</saml:Attribute>
```

**XSPA Organization (Optional)**

An optional string denoting the user's organization. Should only be included when the organization differs from the location of treatment (see `XSPA Locality`).

*Source:* HP assertion from NCP-B

*Suggested usage:* Logging (also to MinLog)

Example:
```
<saml:Attribute FriendlyName="XSPA Organization" Name="urn:oasis:names:tc:xspa:1.0:subject:organization">
  <saml:AttributeValue>Charité – Universitätsmedizin Berlin</saml:AttributeValue>
</saml:Attribute>
```

**XSPA Organization Id (Mandatory)**

An national identifier for the user's organization assigned by the country of treatment, expressed as a URN-encoded OID or HL7 identifier.

*Source:* HP assertion from NCP-B

*Suggested usage:* Logging. (Note: The value in itself has not much meaning in a Danish context. However, as the only mandatory and nationally coded attribute denoting the user's organization it could be uses for backwards traceability.)

Example:
```
<saml:Attribute FriendlyName="XSPA Organization Id" Name="urn:oasis:names:tc:xspa:1.0:subject:organization-id">
  <saml:AttributeValue>urn:oid:1.3.6.1.4.1.44938</saml:AttributeValue>
</saml:Attribute>
```

**EHDSI Healthcare Facility Type (Mandatory)**

A mandatory string denoting the type of healthcare facility, allowed values are: `Hospital`, `Resident Physician`, `Pharmacy` and `Other`.

*Source:* HP assertion from NCP-B

*Suggested usage:* Logging (also to MinLog)

Example:
```
<saml:Attribute FriendlyName="EHDSI Healthcare Facility Type" Name="urn:ehdsi:names:subject:healthcare-facility-type">
  <saml:AttributeValue>Hospital</saml:AttributeValue>
</saml:Attribute>
```

**XSPA Purpose of Use (Mandatory)**

The context for the user's request to access patient data encoded as specified by [https://profiles.ihe.net/ITI/TF/Volume2/ITI-40.html#3.40.4.1.2.3](https://profiles.ihe.net/ITI/TF/Volume2/ITI-40.html#3.40.4.1.2.3), MUST be set to either `TREATMENT` or `EMERGENCY` from the codesystem `urn:oasis:names:tc:xspa:1.0`. An `xsi:type` MUST be specified and set to `CE`. 

*Source:* HP assertion from NCP-B

*Suggested usage:* Access control and logging (also to MinLog)

Example:
```
<saml:Attribute FriendlyName="XSPA Purpose of Use" Name=”urn:oasis:names:tc:xspa:1.0:subject:purposeofuse”>
  <saml:AttributeValue>
    <PurposeOfUse xmlns=”urn:hl7-org:v3” xsi:type=”CE” code=”TREATMENT” codeSystem=”urn:oasis:names:tc:xspa:1.0”/>
  </saml:AttributeValue>
</saml:Attribute>
```

**XSPA Locality (Mandatory)**

The name of the patient treatment location as a string value.

*Source:* HP assertion from NCP-B

*Suggested usage:* Logging (also to MinLog)

Example:
```
<saml:Attribute FriendlyName="XSPA Locality" Name="urn:oasis:names:tc:xspa:1.0:environment:locality">
  <saml:AttributeValue>Pharmacie de Saint-Paul-de-Vence</saml:AttributeValue>
</saml:Attribute>
```

**XUA Patient Id (Mandatory)**

An identifier for the patient that is unique in a Danish context, encoded as `<patient_id>^^^&<OID>&ISO` where OID denotes the assigning authority.

When using CPR-numbers as patient identifiers, the OID `1.2.208.176.1.2` (Danish civil registration system) SHOULD be used.

*Source:* TRC assertion from NCP-B (XSPA subject attribute)

*Suggested usage:* Access control

*Note*: The Danish NCP provides the European NCP form the country of treatment with a patient identifier as part of the "id traits
handshake" / patient discovery (XCPD) interaction that takes place prior to service requests.

For example:

```
<saml:Attribute Name="urn:oasis:names:tc:xacml:2.0:resource:resource-id">
  <saml:AttributeValue>2512484916^^^&amp;1.2.208.176.1.2&amp;ISO</saml:AttributeValue>
</saml:Attribute>
```

**NSIS AssuranceLevel or NIST AssuranceLevel (Mandatory)**

The overall level of assurance of the authentication, preferably expressed through an NSIS AssuranceLevel. Token issuers that are not [NSIS] compliant MUST use a NIST AssuranceLevel.

For NSIS AssuranceLevels allowed values are `Low`, `Substantial` and `High`.

For NIST AssuranceLevels allowed values are `1`, `2`, and `3`.

*Source:* Set by the token issuer based on rules and guidelines from [NSIS] and [NIST].

*Suggested usage:* Access control

NSIS Example:
```
<saml:Attribute Name="https://data.gov.dk/concept/core/nsis/loa">
  <saml:AttributeValue>Substantial</saml:AttributeValue>
</saml:Attribute>
```

NIST Example:
```
<saml:Attribute Name="dk:gov:saml:attribute:AssuranceLevel">
  <saml:AttributeValue>3</saml:AttributeValue>
</saml:Attribute>
```


**IDWS XUA SpecVersion (Mandatory)**

A constant value denoting the version of this specification. MUST be set to `eHDSI-IDWS-XUA-1.0`.

*Source:* -

*Suggested usage:* Protocol handling

Example:
```
<saml:Attribute FriendlyName="IDWS XUA SpecVersion" Name="urn:dk:healthcare:saml:SpecVersion">
  <saml:AttributeValue>eHDSI-IDWS-XUA-1.0</saml:AttributeValue>
</saml:Attribute>
```

**IDWS XUA IssuancePolicy (Mandatory)**

Issuance policy for the token expressed as an URI string value. Token issuers MUST define their own issuance policy/policies and corresponding URI value(s).

*Source:* Set by the token issuer based on local rules.

*Suggested usage:* Access control

Example:
```
<saml:Attribute FriendlyName="IDWS XUA IssuancePolicy" Name="urn:dk:healthcare:saml:IssuancePolicy">
  <saml:AttributeValue>urn:dk:sosi:sts:eHDSI-strict</saml:AttributeValue>
</saml:Attribute>
```


**EHDSI Country of Treatment (Mandatory)**

The country of treatment expressed as a general purpose [ISO 3166](https://en.wikipedia.org/wiki/List_of_ISO_3166_country_codes) two-letter country code (alpha-2).

*Source:* Set by the Danish National Contact Point

*Suggested usage:* Logging (also to MinLog)

Example:
```
<saml:Attribute FriendlyName="EHDSI Country of Treatment" Name="urn:dk:healthcare:saml:CountryOfTreatment">
  <saml:AttributeValue>DE</saml:AttributeValue>
</saml:Attribute>
```

# Example Tokens (non-normative)

Minimal NCP token with valid signature (only mandatory attributes included): https://github.com/Sundhedsdatastyrelsen/epps-bootstrap-poc/blob/main/output/NCP-BST-minimal-nowhitespace-signed.xml

Maximal NCP token with valid signature (all optional attributes included): https://github.com/Sundhedsdatastyrelsen/epps-bootstrap-poc/blob/main/output/NCP-BST-maximal-nowhitespace-signed.xml

# References

<table>
<colgroup>
<col style="width: 29%" />
<col style="width: 70%" />
</colgroup>
<tbody>
<tr>
<td>[eHDSI-SAML]</td>
<td>eHealth Digital Service Infrastructure SAML Profile v 8.0.0, <a href="https://webgate.ec.europa.eu/fpfis/wikis/display/EHDSI/SAML+Profile">https://webgate.ec.europa.eu/fpfis/wikis/display/EHDSI/SAML+Profile</a></td>
</tr>
</tbody>
<tbody>
<tr>
<td>[IDWS-XUA]</td>
<td>Sundhedsdatastyrelsen IDWS XUA – Common SAML attributes for
Healthcare v092</td>
</tr>
<tr>
<td>[NIST]</td>
<td>NIST Special Publication 800-63-3 Digital Identity Guidelines, <a href="https://pages.nist.gov/800-63-3/sp800-63-3.html">https://pages.nist.gov/800-63-3/sp800-63-3.html</a></td>
</tr>
<tr>
<td>[NSIS]</td>
<td>National Standard for Identiteters Sikringsniveauer (NSIS), <a href="https://digst.dk/it-loesninger/standarder/nsis/">https://digst.dk/it-loesninger/standarder/nsis/</a></td>
</tr>
</tbody>
</table>