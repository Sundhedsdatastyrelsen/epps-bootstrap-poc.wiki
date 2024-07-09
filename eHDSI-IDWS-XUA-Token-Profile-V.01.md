# eHDSI IDWS XUA Token Profile v01

# Document History 

| **Version** | **Initials** | **Changes** |
|-------------|--------------|-------------|
| 0.1         | CHG          | First draft |

# Introduction

![image](https://github.com/Sundhedsdatastyrelsen/epps-bootstrap-poc/assets/80597629/0c91ea24-1c14-4ae0-9b5a-70407eed1642)

Example figure illustrating the intended use of the eHDSI IDWS XUA Token
Profile

1)  *Bootstrap tokens issued by NCP*

2)  *IDWS XUA tokens issued by STS*

*Same attributes in both 1) and 2)*

# Generic SAML assertion structure

## Subject

*NameID as issued by European country NCP, backward-traceability,*

*Subject Confirmation – holder of key*

## Lifetime (notbefore/notonorafter)

## Audience restriction

*'STS' for bootstrap token or 'WSP' for idws token*

# SAML attributes

Attributterne fra HP assertionen med en angivelse af hvorvidt de er
mandatory eller ej.

| **Friendly Name** | **Name** | **Mandatory** |
|----|----|:--:|
| ~~XCA Home Community~~ | ~~urn:ihe:iti:xca:2010:homeCommunityId~~ | ~~No~~ |
| ~~XSPA National Provider~~ | ~~urn:oasis:names:tc:xspa:1.0:subject:npi~~ | ~~No~~ |
| XSPA Subject | urn:oasis:names:tc:xspa:1.0:subject:subject-id | Yes |
| XSPA Role | urn:oasis:names:tc:xacml:2.0:subject:role | Yes |
| ~~HITSP Clinical Speciality~~ | ~~urn:ehdsi:names:wp3.4:subject:clinical-speciality~~ | ~~No~~ |
| XSPA permissions | urn:oasis:names:tc:xspa:1.0:subject:hl7:permission | No |
| EHDSI OnBehalfOf | urn:ehdsi:names:subject:on-behalf-of | No |
| XSPA Organization | urn:oasis:names:tc:xspa:1.0:subject:organization | No |
| XSPA Organization Id | urn:oasis:names:tc:xspa:1.0:subject:organization-id | Yes |
| EHDSI Healthcare Facility Type | urn:ehdsi:names:subject:healthcare-facility-type | Yes |
| XSPA Purpose of Use | urn:oasis:names:tc:xspa:1.0:subject:purposeofuse | Yes |
| XSPA Locality | urn:oasis:names:tc:xspa:1.0:environment:locality | Yes |
| XUA Patient Id (fra TRC assertion) | urn:oasis:names:tc:xacml:1.0:resource:resource-id | Yes |

Der forudsættes, at NCP'er som Danmark indgår aftaler med lever op til
EIDAS forordningen og kan præstere et sikringsniveau
'Substantial'/'Betydelig' for deres brugere.

Derfor indgår der:

| **Friendly Name** | **Name** | **Mandatory** |
|----|----|:--:|
| NSIS AssuranceLevel | https://data.gov.dk/concept/core/nsis/loa | Yes\* |
| NIST AssuranceLevel | dk:gov:saml:attribute:AssuranceLevel | Yes\* |
| SpecVersion | urn:dk:healthcare:saml:SpecVersion | Yes |

\* Enten NSIS eller NIST AssuranceLevel

Det ser ikke ud til at behandlingslandet fremgår nogen steder (måske
implicit igennem navnet på behandlingsstedet). Har vi ikke brug for et
'behandlingsland' attribut til at kunne danne meningsfulde indgange til
borgernes MinLog??

## Gennemgang af de enkelte attributter

**XCA Home Community**

En unik OID/URN for brugerens "organisation" tildelt af
behandlings-landet.

*Anvendelse i en dansk kontekst*: Logning? Attributten er optionel og
URN/OID'et giver ikke meget mening i en dansk kontekst.

*Forslag*: Inkluderes/videreføres ikke, men logges i NCP.

**XSPA National Provider**

Ligeledes et optionelt nationalt id for "behandlingsorganisationen".

*Anvendelse i en dansk kontekst*: Logning? Attributværdieng giver ikke
meget mening i en dansk kontekst.

*Forslag*: Inkluderes/videreføres ikke, men logges i NCP.

**XSPA Subject**

Navnet på sundhedspersonen som behandler borgeren. Påkrævet.

*Anvendelse i en dansk kontekst*: Logning (også MinLog).

*Forslag*: Videreføres i uforandret form.

**XSPA Role**

Rolle for sundhedspersonen som behandler borgeren. Påkrævet. Har fast
udfaldsrum (apoteker, læge etc.)

*Anvendelse i en dansk kontekst*: Adgangsstyring

*Forslag*: Videreføres i uforandret form.

**HITSP Clinical Speciality  
**En optionel angivelse af brugerens kliniske speciale.

*Anvendelse i en dansk kontekst*: Måske logning? Er det relevant?

*Forslag*: Inkluderes/videreføres ikke.

**XSPA permissions**

En optionel angivelse af brugerens rettigheder tildelt jf.
behandlingslandet regler. Fast værdirum. Der er defineret et minimumssæt
af rettigheder for de enkelte DSI use cases. Rettighederne supplerer den
strukturelle rolle – dvs. i de tilfælde hvor brugeren gennem
strukturelle rolle ikke vil have adgang jf. dansk lovgivning, <u>kan</u>
(men ikke skal!) der gives adgang på baggrund af medsendte rettigheder
fra behandlingslandet.

*Anvendelse i en dansk kontekst*: Adgangsstyring.

*Forslag*: Videreføres i uforandret form. (Lad det være op til servicen
at afgøre hvorvidt der gives adgang eller ej)

**EHDSI OnBehalfOf**

En optionel angivelse af at brugeren handler på vegne af en anden
behandler. Angives som strukturel rolle for den anden behandler som har
delegeret adgangen. (Navnet på den delegerende fremgår dog ikke nogen
steder, så det kan ikke logges ☹)

*Anvendelse i en dansk kontekst*: Adgangsstyring.

*Forslag*: Videreføres i uforandret form. (Lad det være op til servicen
at afgøre hvorvidt der gives adgang eller ej)

**XSPA Organization**

En optionel angivelse af brugeren organisation, burde kun angives når
det forskelligt fra XSPA Locality.

*Anvendelse i en dansk kontekst*: Logning (også MinLog).

*Forslag*: Videreføres i uforandret form.

**XSPA Organization Id**

Et nationalt id for brugerens organisation angivet som OID eller HL7 id.
Er påkrævet.

*Anvendelse i en dansk kontekst*: Logning. Attributværdien giver i sig
selv ikke mening i en dansk kontekst, men er den eneste kodede værdi der
udpeger brugerens organisation som ikke er optionel.

*Forslag*: Videreføres i uforandret form.  
*Alternativ*: Videreføres i nyt format hvor landekoden for
behandlingslandet indgår.

**EHDSI Healthcare Facility Type**

En angivelse af typen af behandlingssted. Fast værdirum ('Hospital',
'Pharmacy' etc.). Påkrævet.

*Anvendelse i en dansk kontekst*: Logning (også MinLog).

*Forslag*: Videreføres i uforandret form.

**XSPA Purpose of Use**

Konteksten for adgangen, som kan have to faste værdier: "Alm.
behandling", "Værdispring (emergency)". Påkrævet.

*Anvendelse i en dansk kontekst*: Adgangsstyring og logning (også
MinLog).

*Forslag*: Videreføres i uforandret form.

**XSPA Locality**

Navnet på behandlingsstedet. Påkrævet.

*Anvendelse i en dansk kontekst*: Logning (også MinLog).

*Forslag*: Videreføres i uforandret form.

**XUA Patient Id**

En unik patient Id for borgeren i en dansk kontekst. For nu CPR
nummeret, på sigt måske også eCPR-numre. Påkrævet, uddrages af Treatment
Relationship Confirmation tokenet.

*Anvendelse i en dansk kontekst*: Adgangsstyring.

*Forslag*: Attributten skal kunne tolkes af STS og FMK mm. som skal
kunne uddrage CPR nummeret. Den danske NCP danner selv en patient id som
udleveres til den udenlandske NCP som en del af 'id traits
handshaket'/patient discovery (XCPD) forud for servicekaldene. NCP skal
kan derfor mappe patient id som blev udleveret til den udenlandske NCP
(eller udleveres CPR?) til et CPR nummer. Forslag til encoding så krav
til format af urn:oasis:names:tc:xacml:1.0:resource:resource-id
overholdes:  
\<patient_id\>^^^&\<OID\>&ISO, hvor \<OID\> angiver kode-systemet. For
CPR-registeret anvendes '1.2.208.176.1.2'

For eksempel:

\<saml:Attribute
Name="urn:oasis:names:tc:xacml:2.0:resource:resource-id"\>

\<saml:AttributeValue\>2512484916^^^&amp;1.2.208.176.1.2&amp;ISO\</saml:AttributeValue\>

\</saml:Attribute\>

# Example Token (non-normative)

# References

<table>
<colgroup>
<col style="width: 29%" />
<col style="width: 70%" />
</colgroup>
<thead>
<tr>
<th>[eHDSI-SAML]</th>
<th><p>eHealth Digital Service Infrastructure SAML Profile v 8.0.0</p>
<p><a
href="https://webgate.ec.europa.eu/fpfis/wikis/display/EHDSI/SAML+Profile">https://webgate.ec.europa.eu/fpfis/wikis/display/EHDSI/SAML+Profile</a></p></th>
</tr>
</thead>
<tbody>
<tr>
<td>[IDWS-XUA]</td>
<td>Sundhedsdatastyrelsen IDWS XUA – Common SAML attributes for
Healthcare v092</td>
</tr>
</tbody>
</table>