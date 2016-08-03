## Coordination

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