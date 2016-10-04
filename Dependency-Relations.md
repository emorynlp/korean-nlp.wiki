## DISCUSSED/DECIDED 
* `advcl`: adverbial clause modifier
 * take a list  of `ECS`.
* `appos`: no deterministic so don't worry about it.


## TODO
* ACL: clausal modifier of noun
* Any constituent that is not S but modifying a noun phrase.

                           (VP (S-COMP (NP-ADV (S (NP-SBJ (NNC+PCA 양측+이))
                                                  (VP (ADVP (ADV 서로))
                                                      (ADVP (ADV (VJ (NNC+XSJ+ECS 동등+하+게))))
                                                      (VP (VV (NNC+XSV+EAN 인정+하+는)))))
                                               (NP (NNC+PAD 속+에서)))


* `relcl`: relative clause modifier
     * Marked by EAN: 
        * VP ending in EAN
        * S node of the VP has a NP-SBJ trace which is coreferenced with WHNP 
        * Parent S to WHNP is the sister node to the **antecedent NP**
        * "(S (VP 나에게 주어지+`은/EAN`)) (NP `모든 기득권을`) ..."  (redacting second S node for readability)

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

        * "(S (VP 한반도 문제 관련 인터넷 사이트이+`은/EAN`)) (NP 킴소프트에)"

                                (VP (NP-COMP (S (WHNP-1 (-NONE- *op*))
                                                (S (NP-SBJ (-NONE- *T*-1))
                                                   (VP (NP (NPR+NNC 한반도+문제)
                                                           (NNC 관련)
                                                           (NNC 인터넷)
                                                           (NNC+CO+EAN 사이트+이+은)))))
                                             (NP (NPR 킴소프트)
                                                 (PRN ... )
                                                 (PAD 에)))

        * Here's one that's 2 levels deep: "(S (VP (S (VP 최근 대북 의약품 지월을 확대하고 `있+는/EAN`))) (NP 재미교포 `단체이+은/EAN`))) (NP 국제전략화해연구소 ISR은) ..."

            ```
           (S (WHNP-2 (-NONE- *op*))
              (S (NP-SBJ (-NONE- *T*-2))
                 (VP (NP (S (WHNP-1 (-NONE- *op*))
                            (S (NP-SBJ (-NONE- *T*-1))
                               (VP (VP (NP-ADV (NNC 최근))
                                       (VP (NP-OBJ (XPF+NPR 대+북)
                                                   (NNC 의약품)
                                                   (NNC+PCA 지원+을))
                                           (VV (NNC+XSV+ECS 확대+하+고))))
                                   (VX+EAN 있+는))))
                         (NP (NNC+NNC 재미+교포)
                             (NNC+CO+EAN 단체+이+은))))))
           (NP (NNC+NNC+NNC+NNC 국제+전략+화해+연구소)
               (PRN (SLQ -LRB-)
                    (NP (NFW ISR))
                    (SRQ -RRB-))
               (PAU 은)))
            ```

    * Retrospective & Prospective EANs: 
        * For the most part, prospective `을/EAN`s and retrospective `던/EAN` also work the same way:

                          (NP-SBJ (S (WHNP-2 (-NONE- *op*))
                                     (S (NP-SBJ (-NONE- *pro*))
                                        (VP (ADVP (ADV 달리))
                                            (VP (NP-OBJ (-NONE- *T*-2))
                                                (VV+EAN 하+을)))))
                                  (NP (NNC+PCA 말+이)))
 
            ```
              (S (WHNP-1 (-NONE- *op*))
                 (S (NP-SBJ (-NONE- *T*-1))
                    (VP (NP-COMP (NNC+NNC+NNC+PAD 첨단+기술+주+에))
                        (VV+EPF+EAN 몰리+었+던))))
              (NP (NNC+PCA 자금+이)))
            ```


        * Exception: `을/EAN` 것이다
            * I'm supposing EAN presumably modifies `것`. But this no longer looks like your traditional relative clause modification. 
            * "유럽의 다를 나라가 가세하+`을/EAN` 것이라고"

            ```
             (S (NP-SBJ (NP (NPR+PAN 유럽+의))
                        (NP (DAN 다른)
                            (NNC+PCA 나라+이)))
                (VP (VP (NP-COMP (-NONE- *T*-1))
                        (VV (NNC+XSV+EAN 가세+하+을)))
                    (VX (NNX+CO+EFN+PAD 것+이+라+고)))))
            ```
        * Exception: `을/EAN` 수 있다
            * Note there are 2 EANs here, I'm referring to the first one. 

            ```
                             (NP (S (NP-SBJ (-NONE- *pro*))
                                    (VP (VP (NP-OBJ (NP (NPR+NNC+PAN 대우+증권+의))
                                                    (NP (NNC+PCA 가치+을)))
                                            (VV (NNC+XSV+EAN 극대화+시키+을)))
                                        (VX (NNX 수)
                                            (VJ+EAN 있+는))))
                                 (NP (NNC+PCA 방안+이))))
            ```

    * ADJP and EAN
        * Here's a very simple example of relative clause that would otherwise be translated into English as and adjective or adjectival phrase. Unlike the prototypical case, ADJP takes the place of VP:

                           (VP (VP (NP-OBJ (S (WHNP-1 (-NONE- *op*))
                                              (S (NP-SBJ (-NONE- *T*-1))
                                                 (ADJP (VJ (NNC+XSJ+EAN 가난+하+은)))))
                                           (NP (NNC 국가)
                                               (NNC+PCA 이미지+을)))

        * Here's a little more elaborate example

                        (VP (NP-ADV (S (WHNP-3 (-NONE- *op*))
                                       (S (NP-SBJ (-NONE- *T*-3))
                                          (ADJP (NP-ADV (NP (NNC+PAN 항공기+의))
                                                        (NP (S (WHNP-2 (-NONE- *op*))
                                                               (S (NP-SBJ (-NONE- *T*-2))
                                                                  (VP (NP (NNC+XSF+CO+EAN 일반+적+이+은)))))
                                                            (NP (NNC 비행)
                                                                (NNC+PAD 고도+보다))))
                                                (ADJP (VJ+EAN 높+은)))))
                                    (NP (NNC+PAD 고도+에서)))

    * Misc Exceptions: 

        * You have to break through at least one S node before getting to the S node that modifies the antecedent. Though, this following might be an annotation error (?):

        ```
           (VP (NP (S (WHNP-2 (-NONE- *op*))
                           (S (NP-ADV (NNC 작년)
                                      (NNU 12)
                                      (NNX 월))
                              (S (NP-SBJ (NFW+PCA ISR+이))
                                 (VP (S (NP-SBJ (-NONE- *pro*))
                                        (VP (NP-OBJ (NPR+PCA 남포항+을))
                                            (VV+ECS 통하+어)))
                                     (VP (NP-COMP (NPR+PAD 북한+에))
                                         (NP-OBJ (-NONE- *T*-2))
                                         (VV+EAN 보내+은))))))
                        (NP (NP (NNU 20)
                                (NNX+XSF 피트+짜리)
                                (NNC 컨테이너)
                                (NNU 한)
                                (NNX 개)
                                (NNC+PAN 분량+의))
                            (NP (NNC+NNC+PAD 필수+의약품+으로))))))
        ```

* `ccomp`: clausal complement (if S clause is a sister of V, S-COMP, if topicalized clauses are indicated by traces)

    * Prelim notes: ECS: 

                           (VP (S-COMP (NP-SBJ (-NONE- *pro*))
                                       (VP (NP-OBJ (NP (NNC+XSF 용접+용)
                                                           (NNC 고글)
                                                           (PRN (SLQ -LRB-)
                                                                (NNC 보안경)
                                                                (SRQ -RRB-))
                                                           (PAN 의))
                                                   (NP (NNC+PCA 질+을)))
                                           (VV (NNC+XSV+ECS 의심+하+게))))
                               (VV+EAN 하+는))))
    * Prelim notes: quotatives `((이)라)고/PAD` ?

    ```
(S (NP-SBJ (NP (NNC+NNC+PAN 독자+성향+의))
           (NP (NNC 라디오)
               (NNC+XSF+PAU 방송+들+은)))
   (VP (S-COMP (NP-SBJ (NPR 와데)
                       (NNC+PCA 당수+이))
               (VP (NP-OBJ (NP (NNU 60)
                               (NNX 퍼센트)
                               (NNC+PAN 이상+의))
                           (NP (NNC+PCA 지지율+을)))
                   (VV (NNC+XSV+EPF+EFN+PAD 확보+하+었+다+고))))
       (VV+EPF+EFN 말하+었+다))
   (SFN .))
    ```

    ```
                  (VP (S-COMP (NP-SBJ (DAN 이같은)
                                      (NNC+PAU 만남+은))
                                   ...
                                  (VP (NP (S (WHNP-1 (-NONE- *op*))
                                             (S (NP-SBJ (-NONE- *T*-1))
                                                (ADJP (VJ+EAN 적절하+은))))
                                          (NP (NNC+CO+EFN+PAD 행동+이+라+고))))))
                      (VV (NNC+XSV+EFN 생각+하+는다)))
    ```

        * vs. following look like nominal modification?

       (VP (NP-COMP (S (S (NP-SBJ (S (NP-SBJ (NNC+PCA 부채+이))
                                     (ADJP (NP-ADV (NNC+NNC+PAD 회사+자산+보다))
                                           (ADJP (VJ+EAN 많+다는))))
                                  (NP (NP (NNC+PAN 채권단+의))
                                      (NP (NNC+PCA 주장+이))))
                          (VP (NP-OBJ (NNC+PCA 신빙성+을))
                              (VV+EPF+ECS 얻+었+으며)))
                       (S (NP-SBJ (NNC+XSF+PCA 회사+측+이))
                          (VP (NP-OBJ (NNC 부채)
                                      (NNC 지급)
                                      (NNC+PCA 정지+을))
                              (VV (NNC+XSV+EPF+ENM 요청+하+었+기)))))
                    (NP (NNX+PAD 때문+이라고)))
           (VV+EPF+EFN 밝히+었+다)))


           (VP (NP-COMP (SLQ ")
                        (S (NP-SBJ (NP (NP (NNC+NNC 재향+군인)
                                           (NNC 회장))
                                       (SCM ,)
                                       (NP (NNC+NNC+NNC 중소기업+협동조합+중앙회)
                                           (NNC+XSF+PAN 임원+들+의)))
                                   (NP (NNC+PAU 입당+은)))
                           (VP (VP (NP-COMP (NP (NNC+PCJ 법률+과))
                                            (NP (NP (NNC 해당)
                                                    (NNC+PAN 단체+의))
                                                (NP (NNC+PAD 규정+에))))
                                   (VP (ADVP (ADV 전혀))
                                       (VP (VV (NNC+XSV+ECS 저촉+되+지)))))
                               (VX+EAN 않+는)))
                        (NP (NNX 것))
                        (SRQ ")
                        (PAD 이라고))
               (VV+EPF+EFN 밝히+었+다))))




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

* `csubj` - S-SBJ
```
(S (S-SBJ (NP-SBJ pro)
                         (VP (VP (NP-OBJ 미국/NPR+을/PCA)
                                 (VP (NP-ADV 사전/NNC)
                                     (VP (VV 방문/NNC+하/XSV+을/EAN))))
                             (VX 것/NNX+이/CO+은지/EFN+은/PAU)))
                  (VP (VP (VV 확인/NNC+되/XSV+지/ECS))
                      않/VX+는다/EFN+고/PAD)))
       밝히/VV+었/EPF+다/EFN)
   ./SFN)
```
* `nsubj` - S-SBJ
* `nsubjpass` - 토끼가 사자에게 먹혔다
```
(VP 붙잡히/VV+지/ECS))
사로잡히/VV+은/EAN))
```

* `det` - `DAN` (except for adnominal, merge with `predet`)
* `discourse` - `INTJ`
* `dobj` - `OBJ`
* `expl` - we do not have one
* `foreign` - `NFW`
* `goeswith` - separated morphemes or symbols
* `iobj` - do not exist
* `list` - `LST`
* `mark` - (NP: 피츠버그가 춥다는 "것"을) 알았다 (S: 피츠버그가 춥다"고") 말했다 "고" can be a mark
* `mwe` - think it later
* `name` - think it later
* `neg` - 안/ADV, 않/VX, 않/VJ
* `nmod` - (NP-COMP 중국/NPR+으로부터/PAD)
* `npmod` - `NP-ADV`
* `poss` - `의/PAN`
* `nummod` - `NU`
* `parataxis` : (S (S ) (S ))
* `punct`: POS tags
* `remnant`: not annotated
* `reparandum`: not annotated
* `root`: trivial
* `vocative`: `PCA`
