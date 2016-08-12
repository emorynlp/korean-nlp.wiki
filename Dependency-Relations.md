## TODO
* `acl`: clausal modifier of noun
* `relcl`: relative clause modifier
     * Primarily marked by EAN: 
        * VV ending in EAN
        * S node of the VV has a NP-SBJ trace which is coreferenced with WHNP 
        * Parent S to WHNP is the sister node to the **antecedent NP**
        * "(S 나에게 주어지+`은/EAN`) (NP `모든 기득권을`) ..."

            ```
                 (VP (S-COMP (NP-SBJ (-NONE- *pro*))
                             (VP (NP-OBJ (S (WHNP-3 (-NONE- *op*))
                                            (S (NP-SBJ (-NONE- *T*-3))
                                               (VP (NP-COMP (NPN+PAD 나+에게))
                                                   (VV (VV+XSV+EAN 주+어지+은)))))
                                         (NP (DAN 모든)
                                             (NNC+PCA 기득권+을)))
                                 (VV+ENM+PAD 버리+기+으로)))
                     (VV+EPF+EFN 하+었+다))))
            ```

    * Exception: `을/EAN`+것이다
        * "유럽의 다를 나라가 가세하+`을/EAN` 것이라고"

            ```
             (S (NP-SBJ (NP (NPR+PAN 유럽+의))
                        (NP (DAN 다른)
                            (NNC+PCA 나라+이)))
                (VP (VP (NP-COMP (-NONE- *T*-1))
                        (VV (NNC+XSV+EAN 가세+하+을)))
                    (VX (NNX+CO+EFN+PAD 것+이+라+고)))))
            ```


* `ccomp`: clausal complement
* `xcomp`: open clausal complement

## Coordination

* `PCJ` : `conj`
* `ADC` : 그리고
* `ECS` - find morphemes that make it `conj`
 * `으며/ECS` - X -> X including 으며/ECS
 * `으나/ECS`, `지만/ECS`, `거나/ECS`
 * `아니/VJ+라/ECS`
* `VV -> VV VV`

```
(S (NP-SBJ (S (WHNP-1 *op*)
              (S (NP-SBJ *T*-1)
                 (VP (NP-COMP (NP (NP 대한/NPR+상공회의소/NNC)
                                  (NP 김상하/NPR
                                      회장/NNC+의/PAN))
                              (NP 후임/NNC+으로/PAD))
                     (VV 추대/NNC+되/XSV+은/EAN))))
           (NP 박용성/NPR
               OB/NFW
               맥주/NNC
               회장/NNC+은/PAU))
   (VP (NP (S (WHNP-2 *op*)
              (S (NP-SBJ *T*-2)
                 (VP (S (NP-SBJ 재계/NNC+뿐/PAU+만/PAU)
                        (ADJP 아니/VJ+라/ECS))
                     (VP (NP-COMP 체육계/NNC+까지/PAU)
                         (VP (ADVP 널리/ADV)
                             (VP (VV 알리/VV+어지/XSV+은/EAN)))))))
           (NP 인물/NNC+이/CO+다/EFN)))
   ./SFN)
```

```
m_coord.put(PTBTag.C_ADJP  , PatternUtils.createClosedORPattern("ADJP","JJ.*","VBN","VBG"));
m_coord.put(PTBTag.C_ADVP  , PatternUtils.createClosedORPattern("ADVP","RB.*"));
m_coord.put(PTBTag.C_INTJ  , PatternUtils.createClosedORPattern("INTJ","UH"));
m_coord.put(PTBTag.C_PP    , PatternUtils.createClosedORPattern("PP","IN","VBG"));
m_coord.put(PTBTag.C_PRT   , PatternUtils.createClosedORPattern("PRT","RP"));
m_coord.put(PTBTag.C_NAC   , PatternUtils.createClosedORPattern("NP"));
m_coord.put(PTBTag.C_NML   , PatternUtils.createClosedORPattern("NP","NML","NN.*","PRP"));
m_coord.put(PTBTag.C_NP    , PatternUtils.createClosedORPattern("NP","NML","NN.*","PRP"));
m_coord.put(PTBTag.C_NX    , PatternUtils.createClosedORPattern("NX"));
m_coord.put(PTBTag.C_VP    , PatternUtils.createClosedORPattern("VP","VB.*"));
m_coord.put(PTBTag.C_S     , PatternUtils.createClosedORPattern("S","SINV","SQ","SBARQ"));
m_coord.put(PTBTag.C_SBAR  , PatternUtils.createClosedORPattern("SBAR.*"));
m_coord.put(PTBTag.C_SBARQ , PatternUtils.createClosedORPattern("SBAR.*"));
m_coord.put(PTBTag.C_SINV  , PatternUtils.createClosedORPattern("S","SINV"));
m_coord.put(PTBTag.C_SQ    , PatternUtils.createClosedORPattern("S","SQ","SBARQ"));
m_coord.put(PTBTag.C_WHNP  , PatternUtils.createClosedORPattern("NN.*","WP"));
m_coord.put(PTBTag.C_WHADJP, PatternUtils.createClosedORPattern("JJ.*","VBN","VBG"));
m_coord.put(PTBTag.C_WHADVP, PatternUtils.createClosedORPattern("RB.*","WRB","IN"));
```

Small clause?

## Open clausal subject

```
(TOP (S (NP-SBJ-1 (NP (NNP Rudolph)
                      (NNP Agnew))
                  (, ,)
                  (UCP (ADJP (NML (CD 55)
                                  (NNS years))
                             (JJ old))
                       (CC and)
                       (NP (NP (JJ former)
                               (NN chairman))
                           (PP (IN of)
                               (NP (NNP Consolidated)
                                   (NNP Gold)
                                   (NNP Fields)
                                   (NNP PLC)))))
                  (, ,))
        (VP (VBD was)
            (VP (VBN named)
                (NP-2 (-NONE- *-1))
                (S-CLR (NP-SBJ (-NONE- *PRO*-2))
                       (NP-PRD (NP (DT a)
                                   (JJ nonexecutive)
                                   (NN director))
                               (PP (IN of)
                                   (NP (DT this)
                                       (JJ British)
                                       (JJ industrial)
                                       (NN conglomerate)))))))
        (. .)))

(TOP (S (NP-SBJ-1 (JJR Longer)
                  (NNS maturities))
        (VP (VBP are)
            (VP (VBN thought)
                (S (NP-SBJ (-NONE- *-1))
                   (VP (TO to)
                       (VP (VB indicate)
                           (NP (VBG declining)
                               (NN interest)
                               (NNS rates))
                           (SBAR-PRP (IN because)
                                     (S (NP-SBJ (PRP they))
                                        (VP (VBP permit)
                                            (NP-2 (NN portfolio)
                                                  (NNS managers))
                                            (S (NP-SBJ (-NONE- *PRO*-2))
                                               (VP (TO to)
                                                   (VP (VB retain)
                                                       (NP (ADJP (RB relatively)
                                                                 (JJR higher))
                                                           (NNS rates))
                                                       (PP-TMP (IN for)
                                                               (NP (DT a)
                                                                   (JJR longer)
                                                                   (NN period))))))))))))))
        (. .)))
```