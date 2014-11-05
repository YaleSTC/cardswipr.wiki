Relevant UML Sequence Diagrams of the application, using http://weidagang.github.io/text-diagram/

## Magnetic Card-Swipe Lookup
```
object YaleIDLookup YaleCardSwipe YaleLDAP
YaleIDLookup->YaleCardSwipe: magnetic or prox number
note right of YaleCardSwipe: lookup in YaleIDCardLookup API
YaleCardSwipe->YaleIDLookup: UPI
YaleIDLookup->YaleLDAP: UPI
note right of YaleLDAP: directory lookup (LDAP)
YaleLDAP->YaleIDLookup: useful hash of person attributes
```
```
+---------------+                 +---------------+                          +-----------+
| YaleIDLookup  |                 | YaleCardSwipe |                          | YaleLDAP  |
+---------------+                 +---------------+                          +-----------+
        |                                 |                                        |
        | magnetic or prox number         |                                        |
        |-------------------------------->|                                        |
        |                                 | ---------------------------------\     |
        |                                 |-| lookup in YaleIDCardLookup API |     |
        |                                 | |--------------------------------|     |
        |                                 |                                        |
        |                             UPI |                                        |
        |<--------------------------------|                                        |
        |                                 |                                        |
        | UPI                             |                                        |
        |------------------------------------------------------------------------->|
        |                                 |                                        | --------------------------\
        |                                 |                                        |-| directory lookup (LDAP) |
        |                                 |                                        | |-------------------------|
        |                                 |                                        |
        |                                 |       useful hash of person attributes |
        |<-------------------------------------------------------------------------|
        |                                 |                                        |
```


## NetID or Email Lookup
```
object YaleIDLookup YaleLDAP2 YaleLDAP
YaleIDLookup->YaleLDAP2: netid or email
note right of YaleLDAP2: lookup in LDAP
YaleLDAP2->YaleIDLookup: UPI
YaleIDLookup->YaleLDAP: UPI
note right of YaleLDAP: directory lookup (LDAP)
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
        |                  UPI |                        |
        |<---------------------|                        |
        |                      |                        |
        | UPI                  |                        |
        |---------------------------------------------->|
        |                      |                        | --------------------------\
        |                      |                        |-| directory lookup (LDAP) |
        |                      |                        | |-------------------------|
        |                      |                        |
        |              useful hash of person attributes |
        |<----------------------------------------------|
        |                      |                        |
```