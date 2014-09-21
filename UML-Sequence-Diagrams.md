Relevant UML Sequence Diagrams of the application, using http://weidagang.github.io/text-diagram/

## Magnetic Card-Swipe Lookup
```
object YaleIDLookup YaleCardSwipe YaleLDAP
YaleIDLookup->YaleCardSwipe: magnetic id number
note right of YaleCardSwipe: lookup in Oracle
YaleCardSwipe->YaleIDLookup: uid
YaleIDLookup->YaleLDAP: uid
note right of YaleLDAP: lookup more relevant information
YaleLDAP->YaleIDLookup: useful hash of person attributes
```
```
+---------------+            +---------------+            +-----------+
| YaleIDLookup  |            | YaleCardSwipe |            | YaleLDAP  |
+---------------+            +---------------+            +-----------+
        |                            |                          |
        | magnetic id number         |                          |
        |--------------------------->|                          |
        |                            | -------------------\     |
        |                            |-| lookup in Oracle |     |
        |                            | |------------------|     |
        |                            |                          |
        |                        uid |                          |
        |<---------------------------|                          |
        |                            |                          |
        | uid                        |                          |
        |------------------------------------------------------>|
        |                            |                          | -----------------------------------\
        |                            |                          |-| lookup more relevant information |
        |                            |                          | |----------------------------------|
        |                            |                          |
        |                      useful hash of person attributes |
        |<------------------------------------------------------|
        |                            |                          |
```

## Prox-Card Lookup
```
object YaleIDLookup YaleProxCard YaleLDAP
YaleIDLookup->YaleProxCard: prox card number
note right of YaleProxCard: lookup in Oracle
YaleProxCard->YaleIDLookup: uid
YaleIDLookup->YaleLDAP: uid
note right of YaleLDAP: lookup more relevant information
YaleLDAP->YaleIDLookup: useful hash of person attributes
```
```
+---------------+          +---------------+            +-----------+
| YaleIDLookup  |          | YaleProxCard  |            | YaleLDAP  |
+---------------+          +---------------+            +-----------+
        |                          |                          |
        | prox card number         |                          |
        |------------------------->|                          |
        |                          | -------------------\     |
        |                          |-| lookup in Oracle |     |
        |                          | |------------------|     |
        |                          |                          |
        |                      uid |                          |
        |<-------------------------|                          |
        |                          |                          |
        | uid                      |                          |
        |---------------------------------------------------->|
        |                          |                          | -----------------------------------\
        |                          |                          |-| lookup more relevant information |
        |                          |                          | |----------------------------------|
        |                          |                          |
        |                    useful hash of person attributes |
        |<----------------------------------------------------|
        |                          |                          |
```

## NetID or Email Lookup
```
object YaleIDLookup YaleLDAP2 YaleLDAP
YaleIDLookup->YaleLDAP2: netid or email
note right of YaleLDAP2: lookup in LDAP
YaleLDAP2->YaleIDLookup: uid
YaleIDLookup->YaleLDAP: uid
note right of YaleLDAP: lookup more relevant information
YaleLDAP->YaleIDLookup: useful hash of person attributes
```
```
+---------------+        +-----------+            +-----------+
| YaleIDLookup  |        | YaleLDAP2 |            | YaleLDAP  |
+---------------+        +-----------+            +-----------+
        |                      |                        |
        | netid or email       |                        |
        |--------------------->|                        |
        |                      | -----------------\     |
        |                      |-| lookup in LDAP |     |
        |                      | |----------------|     |
        |                      |                        |
        |                  uid |                        |
        |<---------------------|                        |
        |                      |                        |
        | uid                  |                        |
        |---------------------------------------------->|
        |                      |                        | -----------------------------------\
        |                      |                        |-| lookup more relevant information |
        |                      |                        | |----------------------------------|
        |                      |                        |
        |              useful hash of person attributes |
        |<----------------------------------------------|
        |                      |                        |
```