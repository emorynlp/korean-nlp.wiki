## ADJ: Adjective

Kaist
* `paa`: attributive adjective - 기쁘(게), 새롭(게), 있/없(다)
* `mma`: attributive adnoun - 몇(개), 모든, 오랜, 옛

Penn
* `VJ`: adjective - 예쁘, 다르
* `DAN`-1: adnominal - 새, 헌

Notes
* `paa` = `VJ`
* `mma` = subset of `DAN` where the subset can be found from a lexicon

## ADP: Adposition

Kaist
* `jca`: adverbial case particle
* `jcc`: complemental case particle - 이/가
* `jcs`: subjective case particle - 이/가
* `jco`: objective case particle - 를/을/ㄹ
* `jcm`: adnominal case particle - (나)의, 란/라는
* `jcv`: vocative case particle
* `jxt`: topical auxiliary - only 은/는
* `jcr`: quotative - (있다/이라/하다)고
* `jxc`: common auxiliary - (으로/JCA+)부터/JXC, (속/ncn+에서/jca+)만/jxc, (세번씩)이나, (하/pvg+더라/ecs+)도/jcx
* `jct`: comitative case particle - 하고

Penn
* `PCA`: case postposition - 이/가, 을/를, 의, 야
* `PAD`: adverbial postposition - 에서, 로
* `PAU`: auxiliary postposition - 만, 도, 는, 마저

Notes
* `jca` = `PAD`
* `jcc` = `PCA` with comp-tag
* `jcs` = `PCA` with subject-tag
* `jco` = `PCA` with lexicon or object-tag
* `jcm` = `PAN`
* `jcv` = `PCA` with lexicon
* `jxt` = `PAU` with lexicon
* `jcr` = `PAD` with lexicon
* `jxc` = `PAU|PAD` with lexicon
* `jct` = `PAD`

Maps
* `PCA` = `jcc`, `jcs`, `jco`, `jcv`
* `PAD` = `jca`, `jcr`, `jct`, `jxc-1`
* `PAU` = `jxt`, `jxc-2` 
* `PAN` = `jcm`

## ADV: Adverb

Kaist
* `mag`: general adverb - 그대로, 앞서, 한창
* `mad`: demonstrative adverb - 이렇게, 그렇게, 아무리
* `xsa`: adverb DS - (상당)히, (충분)히

Penn
* `ADV`: verbal or clausal adverb - 매우, 조용히, 제발

Notes
* `ADV` = `mag` and `mad`
* `xsa`: concatenate and make it `ADV`

## AUX: Auxiliary Verb

Kaist
* `px`: auxiliary verb - 있(다), 보(다), 하(다), 않(다), 되(다)...

Penn
* `VX`: auxiliary predicate - 있, 하

Note
* `VX` = `px`

## CONJ: Coordinating Conjunction

Kaist
* `ecc`: coordinate conjunction ending marker - (하)며, (않)고, (하면서)도
* `jcj`: conjunctive case particle - 와,과
* `maj`: conjunctive adverb - 하지만, 한편, 그리고, 그러나

Penn
* `ADC`: conjunctive adverb - 그리고, 그러나, 및, 혹은
* `PCJ`: conjunctive postposition - 와, 과, 하고
* `ECS`: without subordinate

Note
* `jcj` = `PCJ`
* `maj` = `ADC`

## DET: determiner

Kaist
* `mmd`: demonstrative adnoun - 그, 이, 어느, 어떤, 그런
* `pad`: demonstrative adverbial - 이러하(ㄴ), 그러하(ㄴ), 그러하/PAD+ㄴ/etm; 그러한

Penn
* `DAN`-2: adnominal - 그, 그러한

Note
* `DAN`-2 = `mmd` + `pad`

## INTJ: interjection

Kaist
* `ii`: interjection - 자, 여보, 말입니다

Penn
* `IJ`: interjection - 아, 아이고

Notes:
* `ii` = `IJ`

## NOUN: noun

Kaist
* `nbn`: non-unit bound noun - 것, 때문, 자
* `nbu`: unit bound noun - 마리, (세)번(씩), 번째, (10)원
* `ncn`: non-predicative common noun - 이번, 회사, 대학
* `ncpa`: active-predicative common noun - 금지, 생각, 의미
* `ncps`: stative-predicative common noun - 가능, 위험, 무뚝뚝, 조용

Penn
* `NNC`: common noun - 학교, 컴퓨터
* `NNX`: dependent noun - 것, 등, 년, 달러

Note
* `NNX` = `nbn` + `nbu`
* `NNC` = `ncn` + `ncpa` + `ncps`

## NUM: numeral

Kaist
* `nnc`: cardinal numeral - 한/두(가지)
* `nno`: ordinal numeral - 1995(년), 첫째,몇째

Penn
* `NNU`: Number	하나, 첫째, 세, 1, 20

Note
* `NNU` = `nnc` + `nno`

## PART: particle

Kaist
* `ef`: final EM
* `ep`: pre-final EM
* `etm`: adnominalizing EM - (생각+하/xsv+)ㄹ
* `ecx`: auxiliary conjunction EM - (생각하)지 (않았다), (해결하)려고(하다)
* `etn`: nominalizing EM - (제시+하/xsv+)ㅁ/+(으로/jca)
* `xp`: prefix
* `xsn`: noun DS - 님, 들...
* `xsm`: adjective DS - (가능)하(다)
* `xsv`: verb DS
* `jxf`: final auxiliary - 요

Penn
* `EFN`: final ending - 는다, 니, 는지, 어라, 자, 구나
* `EPF`: pre-final ending - 었, 시, 겠
* `EAN`: adnominal ending - 는/ㄴ
* `EAU`: auxiliary ending - 아, 게, 지, 고
* `ENM`: nominal ending - 기, 음
* `XPF`: prefix - 제, 각, 매
* `XSF`: suffix - 님, 들, 적
* `XSJ`: adjectivization suffix - 스럽, 답, 하
* `XSV`: verbalization suffix - 하, 되, 시키

Note
* `jxf` = `요|만/PAU`
* `EAU` = `ecx`

## PRON: pronoun

Kaist
* `npd`: demonstrative pronoun - 그것, 무엇, 그거, 우리, 어디
* `npp`: personal pronoun - 그, 나, 내, 자기

Penn
* `NPN`: pronoun - 그, 이것, 무엇

Note
* `NPN` = `npd` + `npp`
* Check out for the case of `내/npp`

## PROPN: proper noun

Kaist
* `nq`: proper noun

Penn
* `NPR`: proper noun - 한국, 클린톤

Note
* `PPR` = `nq`

## PUNCT: punctuation

Kaist
* `sp`: , :
* `sf`: . ? !
* `sl`: left quote
* `sr`: right quote

Penn
* `SCM`: ,
* `SFN`: . ! ?
* `SLQ`: ( {
* `SRQ`: ) }

Note
* `SCM` = `sp`
* `SFN` = `sf`
* `SLQ` = `sl`
* `SRQ` = `sr`
* Separate `SSY` for `sd` if possible; otherwise, `sd` = `SSY`

## SCONJ: subordinating conjunction

Kaist
* `ecs`: subordinate conjunction EM - (연구 하/xsv+)더라(도/jxc), (쉽/paa+)게/ecs

Penn
* `ECS`: coordiate, subordinate, adverbial ending - 고, 므로, 게, 다고, 라고

Note
* `ECS` = `ecs` + `ecc`

## SYM: symbol

Kaist
* `su`: symbols - $ %

Penn
* `SSY`: symbols - $ %

Note
* `SSY` = `su`

## VERB: verb

Kaist
* `pvd`: demonstrative verb - 그러(기,기에,려면,면서,ㅁ으로서...)
* `pvg`: general verb - 받(겠다), 떠나(다)
* `jp`: predicative marker - 이 : (때문)이(다), (이러한 것)이(다)

Penn
* `VV`: verb - 가, 먹
* `CO`: copula - 이

Note
* `VV` = `pvd` + `pvg`
* `CO` = `jp`

## X: other

Kaist
* `f`: foreign word

Penn
* `NFW`: foreign word - Clinton, computer
* `LST`: list - a., (b), 2,3,1, 가, 나, 

Note
* `NFW` = `f`