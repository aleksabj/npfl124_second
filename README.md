NPFL124 Natural Language Processing: Assignment 2 data
======================================================

Lecturer: Pavel Pecina <pecina@ufal.mff.cuni.cz>
Web: https://ufal.mff.cuni.cz/courses/npfl124
Year: 2025/26

Contents of this document

1. [Introduction](#1-introduction)
2. [Package contents](#2-package-contents)
3. [File formats](#3-file-formats)
4. [Terms of use](#4-terms-of-use)

## 1. Introduction 

This is the specification of the data used for the assignment required to
complete the Natural Language Processing (NPFL124) at the Faculty of
Mathematics and Physics, Charles University.
    
## 2. Package Contents

 - documents_cs -- a directory containing 221 files with the total of 81,735
     documents in Czech (see format description in Sec 3.1)

 - documents_en -- a directory containing 365 files with the total of 88,110
     documents in English (see format description in Sec 3.1)
   
 - documents_cs.lst -- a list of 221 filenames containing the Czech documents
 - documents_en.lst -- a list of 365 filenames containing the English documents

 - qrels-train_cs.xml -- relevance judgements for the Czech training topics
 - qrels-train_en.xml -- relevance judgements for the English training topics
     (see format description in Sec 3.4)
   
 - topics-train_cs.xml -- specification of the training topics in Czech
 - topics-train_en.xml -- specification of the training topics in English

 - sample-results.res -- example of result file (see Sec 3.3)

 - README.md -- this file
 
## 3. File Formats

### 3.1 Document Format

The document format uses labeled bracketing expressed in the style of SGML.
The SGML DTD used for verification at TREC/CLEF is included in the archive.
The files, however, are not guaranteed to be valid.

The philosophy in the formatting has been to preserve as much of the original
structure of the articles as possible, but to provide enough consistency to
allow simple decoding of the data.

Every document is bracketed by <DOC> </DOC> tags and has a unique document
number, bracketed by <DOCNO> </DOCNO> tags. The set of tags varies depending
on the language (see the DTD for more details). The Czech documents typically
contain the following tags (with corresponding end tags):
   
  <DOC>
  <DOCID>
  <DOCNO>
  <DATE>
  <GEOGRAPHY>
  <TITLE>
  <HEADING>
  <TEXT>

The English tag set is much richer than Czech. See the included README file. 

### 3.2 Topic Format

Topic specification uses the following markup:

  <top lang="xx">
  <num>
  ...
  </num>
  <title>
  ...
  </title>
  <query>
  ...
  </query>
  <desc>
  ...
  </desc>
  <narr>
  ...
  </narr>
  </top>

### 3.3 Result File Format 

The format of the system results (.res files) is two space-separated columns:
  1. qid -- the query ID (num from the topic file, see 3.2)
  2. docno -- the document number (from the document files, see 3.1) 

Example:
  10.2452/401-AH LN-20020201065
  10.2452/401-AH LN-20020102011

### 3.4 Query Relevance Format 

Relevance for each "docno" to "qid" is determined from train.qrels, which
contains 4 columns:
  1. qid
  2. iter (ignore)
  3. docno
  4. rel 

"qid" and "docno" fields are as described above, and "rel" is a Boolean (0/1)
indicating whether the document is a relevant response for the query (1) or not
relevant response to the query (0).

Example:
 10.2452/401-AH 0 LN-20020201065 1
 10.2452/401-AH 0 LN-20020201066 0

 Document LN-20020201065 is relevant to topic 10.2452/401-AH.
 Document LN-20020201066 is not relevant to topic 10.2452/401-AH.
 
## 4. Terms of Use

The data in this package (documents, topics, relevance assessment) may not be
distributed and/or shared in any way and can be used only for the purpose of
completing the assignment of the NPFL124 Natural Language Processing at the
Faculty of Mathematics and Physics, Charles University.
