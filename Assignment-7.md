Due date: 22.6.2023 23:59 

# Hearst Patterns

## Introduction

In this assignment, we will see an interesting application using regular expressions.

[Hypernymy](https://en.wikipedia.org/wiki/Hyponymy_and_hypernymy) (also called IS-A relation) is a semantic relation between two noun phrases, hypernym and hyponym,
such that the hyponym is a subtype of the hypernym. For example, _cat_ and _dog_ are hyponym of _animal_ because they are types of animals. 
Hypernym relations are hierarchical, so a word can have multiple hypernyms. For example, _dog_ is a hyponym of _animal_, _canine_ and _mammal_.  

Hypernym relations are important and fundamental for many tasks. To illustrate that, let's consider the following question-answering example:

```
Document: 
After eating a delicious meal, Yossi took a dessert made of banana.

Question:
Which fruit did Yossi eat?
```

Knowing that `banana` is a `fruit` can help an automatic system for question answering to answer correctly the answer
`banana` and not `meal`.

A well-established approach to infer such relations is using lexico-syntactic patterns, often called 
Hearst patterns (as the idea was introduced by Marti Hearst in [this](https://www.aclweb.org/anthology/C92-2082.pdf) paper). 
For example, given the sentence "_semitic languages_ **such as** _Hebrew_ or _Arabic_ are composed of consonants and voyels", we can infer that both _Hebrew_ and _Arabic_ are semitic languages. Such relations can be retrieved using a simple regular expression. 


## Hypernym Discovery 


In this assignment, your goal is to find all the hypernyms of a given word in a large collection of text. 

To that end, create a class file called `DiscoverHypernym` (directly under `src`) with a main method that will get 2 arguments: (1) the absolute path to the directory of the corpus (explained [below](#corpus-large-collection-of-texts)) and (2) a _lemma_.  

Your program will read all the files in the directory, find all the possible hypernyms of the input _lemma_ that match the [Hearst Patterns](#hearst-patterns) and print them to the console as follows.  


```
hypernym1: (x)
hypernym2: (x)
...
```

where (x) corresponds to the number of occurrences of the relations (across all possible patterns) in the corpus. 
Hypernyms need to be sorted in a descending order according to (x).

If the input word doesn't appear in the corpus, you should print: 
`The lemma doesn't appear in the corpus.`

### Corpus (large collection of texts)

Databases of hypernym relations are usually constructed over a **huge** corpus (e.g all Wikipedia articles, 
millions of website contents). As you don't have the computational resources to process such input
in a reasonable run-time, we provide you a subset of articles in English. Please download [here](https://drive.google.com/drive/folders/11aVnX9r-k5iy2GafZd-o5lBBgeNRuFDN?usp=sharing) the compressed data, unzip it and put the directory wherever you want. Each document is composed 
of a list of paragraphs, a paragraph per line. In each paragraph, words and punctuations are separated by space. 

As mentioned earlier, hypernym relations are semantic relations between two 
[noun phrases](https://en.wikipedia.org/wiki/Noun_phrase) (NP)
which can include multiple words. In the example above, "Hebrew" and "Arabic" are subtypes 
of "semitic languages" and not only "languages". 
Although finding NPs in a text is a problem on its own, we already did that for you and annotated
(automatically) all NPs in the text in the following format.  

```
... <np>semitic languages</np> such as <np>Hebrew</np> or <np>Arabic</np> 
are composed of <np>consonants</np> and <np>voyels</np> .
```

It's not a linguistic course, so it's OK if you don't understand how NPs are constructed, just treat them as a span of words.


Notice that we don't want to differentiate between "animals ⟶ cat", "animal ⟶ cats" or 
"animal ⟶ cat" as they capture the same relation. To do so, we should use the canonical form for each NPs, which is also called [lemma](https://en.wikipedia.org/wiki/Lemma_(morphology)). 
Again, since this is not a linguistic course, we already lemmatized all NPs so that you don't need to find their canonical form. 
In addition, we also don't want to distinguish between "Animal --> cat" and "animal --> cat". Therefore, all the texts in the corpus are lowercase. 

### Hearst Patterns 

There are a lot of Hearst patterns, but you'll implement only a partial list, as described below. For brevity, we omit the NP tags from the examples 
but they appear in the data (`{}` means optionally): 


1. `NP {,} such as NP {, NP, ..., {and|or} NP}`.  
In this pattern, the first NP is the hypernym and the NPs after the words "such as" are hyponyms.   
Example: "semitic languages such as Hebrew or Arabic are composed of consonants and voyels"  
semitic language ⟶ Hebrew  
semitic language ⟶ Arabic  

2. `such NP as NP {, NP, ..., {and|or} NP}`   
Here again, the first NP is the hypernym and the NPs after the words "as" are hyponyms.   
Example: "courses taught by such lecturers as Yair, Arie, Amitai and Hodyah are great"   
lecturers ⟶ Yair  
lecturers ⟶ Arie
lecturers ⟶ Amitai  
lecturers ⟶ Hodyah  

3. `NP {,} including NP {, NP, ..., {and|or} NP}`    
Here again, the first NP is the hypernym and the NPs after the words "including" are hyponyms. 

4. `NP {,} especially NP {, NP, ..., {and|or} NP}`    
Here again, the first NP is the hypernym and the NPs after the words "especially" are hyponyms.

5. `NP {,} which is {{an example|a kind|a class} of} NP`       
Here, the first NP is the hyponym and the second in a hypernym. 
Example: "Object oriented programming, which is an example of a computer science course" 
You should accept the following: (the "," is optionally)
    - NP {,} which is NP
    - NP {,} which is an example of NP
    - NP {,} which is a kind of NP
    - NP {,} which is a class of NP


The same relation (e.g animal ⟶ dog) can appear using multiple patterns. For each relation, you need to count how many times it appears in **overall**.

## Notes
 
* As the process is fully automatic, the list of hypernym-hyponym relations will include inevitable noise. 
There are many ways to reduce the noise but it's out of the scope of this assignment, so it's OK if some relations don't make sense.
* Unlike previous assignments, we don't provide you any skeleton of code 
and don't ask you how to structure your classes or how to name them (except the class `DiscoverHypernym` with the main function). 
We assume (and expect!) that you have already acquired sufficient knowledge to decide yourself
how to build your solution.   
* You may loose points if your code doesn't respect the OOP paradigms that we learnt during the course.
* **Be careful to submit in the correct format, your code will be tested automatically, so any deviation from the 
required format will be penalized.**
* You're highly recommended to check your regular expressions on an online platform such as [regex101](https://regex101.com/) before applying it on the full corpus.
* Since the corpus is still big, don't debug your code on the full corpus. Instead, you can create your own files and see if your regex catch them.  
  
**PLEASE DON'T SUBMIT THE CORPUS !!!!!**




### What to submit?

You need to submit at least the class `DiscoverHypernym` (directly under `src`!!) as well as all other classes (and packages) that are needed to run these scripts.

As in previous assignments, we provide you the [build.xml](code/ass7/build.xml) with the
with the targets `run` for running `DiscoverHypernym`. Please follow the submission guidelines and 
submit a zip file with the folder `src` (without the `build.xml` file):

```bash
unzip ass7.zip 
ant compile 
ant run
```

Good luck and enjoy your last OOP assignment!


### Examples:

Input: "computer science"
```
discipline: (30)
field: (18)
area: (15)
other discipline: (10)
science: (7)
department: (7)
related discipline: (5)
academic discipline: (5)
study: (5)
various field: (4)
doe: (4)
various subject field: (4)
all discipline: (3)
many discipline: (3)
various discipline: (3)
other program: (3)
computer-intensive area: (3)
interdisciplinary research area: (3)
computationally-based discipline: (3)
a related discipline: (3)
the natural science: (2)
separate discipline: (2)
the college: (2)
many diverse academic discipline: (2)
modern information processing: (2)
diverse discipline: (2)
knowledge-based industry: (2)
interest: (2)
topic: (2)
other degree: (2)
subject: (2)
new discipline: (2)
information management: (2)
diverse field: (2)
other major: (2)
several discipline: (2)
noaa-related field: (2)
a relevant field: (2)
hard science: (1)
high school course: (1)
computational science: (1)
a related field: (1)
different field: (1)
relevant discipline: (1)
an entire university degree: (1)
school subject: (1)
other course: (1)
other department: (1)
physic: (1)
course: (1)
many other department: (1)
popular major: (1)
several field: (1)
a discipline: (1)
quantitative discipline: (1)
more technical area: (1)
major: (1)
free elective: (1)
another discipline: (1)
own right: (1)
cross-cut several discipline: (1)
science discipline: (1)
such scientific topic: (1)
more other discipline: (1)
technical course: (1)
critical knowledge-based industry: (1)
the state: (1)
most high-demand field: (1)
workforce: (1)
many area: (1)
high-demand campus program: (1)
high-demand field: (1)
such disparate field: (1)
educational discipline: (1)
the field: (1)
teacher education: (1)
a program: (1)
an appropriate department: (1)
rule-based domain: (1)
technical degree: (1)
research area: (1)
science course: (1)
language technology: (1)
such field: (1)
thing: (1)
yale: (1)
core facility: (1)
another field: (1)
many relevant degree: (1)
other simmons program: (1)
the information profession: (1)
engineering-related book: (1)
a quantitative discipline: (1)
interdisciplinary skill: (1)
conventional research field: (1)
many other field: (1)
foundation course: (1)
application: (1)
career interest: (1)
practice: (1)
diverse scientific field: (1)
non-business discipline: (1)
degree program: (1)
other field: (1)
prominent bioinformatic research discipline: (1)
theoretical science: (1)
more fundamental scientific discipline: (1)
a second field: (1)
academic field: (1)
an area: (1)
special interest area: (1)
skill: (1)
quantitative methodology: (1)
term: (1)
program: (1)
activity: (1)
offering: (1)
the physical science: (1)
multidisciplinary approach: (1)
information systems technology: (1)
information: (1)
a technical degree: (1)
various background: (1)
key subject: (1)
other area: (1)
other computing job: (1)
an appropriate subject: (1)
other graduate program: (1)
information-focused discipline: (1)
several different discipline: (1)
mathematical skill: (1)
more practical profession: (1)
several different scientific field: (1)
quantitiative field: (1)
this concentration: (1)
other science department: (1)
practical pursuit: (1)
local student: (1)
scientific discipline: (1)
certificate program: (1)
specialty degree: (1)
professional program: (1)
mathematics-based field: (1)
career option: (1)
background: (1)
related field: (1)
scientific topic: (1)
some field: (1)
help: (1)
many field: (1)
language science: (1)
cognate field: (1)
several academic department: (1)
most profession: (1)
a programming class: (1)
sophisticated mathematical knowledge: (1)
```


Input: "bar-ilan university" 
```
The lemma doesn't appear in the corpus.
```

Input: ashdod
```
coastal settlement: (1)
```


Input: banana 
```
crop: (7)
fruit: (5)
commodity: (4)
vegetable: (4)
food: (3)
other crop: (3)
fresh fruit: (3)
foods: (2)
low-fat food: (2)
cash crop: (2)
traditional staple: (2)
the island: (2)
easy-to-digest food: (2)
own ice cream flavor: (1)
some food: (1)
overripe fruit: (1)
others: (1)
winter squash: (1)
many subsistence crop: (1)
major staple crop: (1)
potassium: (1)
the eu: (1)
several food product: (1)
certain crop: (1)
sub-tropical crop: (1)
familiar food crop: (1)
a few primary product: (1)
good: (1)
tropical crop: (1)
subtropical crop: (1)
key agricultural good: (1)
other fruit: (1)
salicylate: (1)
the sweeter fruit: (1)
sweet food: (1)
indian fruit: (1)
supply: (1)
the car: (1)
specimen: (1)
madagascar: (1)
western africa: (1)
calorie: (1)
other high-carbohydrate food: (1)
more traditional export: (1)
a few subsistence crop: (1)
healthy snack: (1)
thin-walled cultivar: (1)
adequate nutritional content: (1)
many fruit tree: (1)
produce: (1)
lush landscaping: (1)
leaf: (1)
tropical fruit: (1)
single-crop dependency: (1)
every day: (1)
exotic food: (1)
item: (1)
various item: (1)
many-seeded berry: (1)
complex carbohydrate: (1)
bland food: (1)
the fore: (1)
agriculture: (1)
agricultural commodity: (1)
fresh whole produce: (1)
major export product: (1)
traditional commodity: (1)
many exotic tree: (1)
major commodity crop: (1)
leafy material: (1)
traditional crop: (1)
other pesticide-intensive crop: (1)
```

Input: google 
```
search engine: (29)
a search engine: (14)
company: (7)
other search engine: (5)
popular search engine: (5)
service: (4)
web search engine: (3)
some search engine: (3)
internet search engine: (3)
an internet search engine: (3)
player: (2)
directory: (2)
a web search engine: (2)
general search engine: (2)
search company: (2)
major player: (2)
engine: (2)
technology company: (2)
newer search engine: (2)
internet company: (2)
content owner: (2)
several company: (2)
corporation: (2)
standard security protocol: (2)
many party: (1)
international company: (1)
tool: (1)
portal site: (1)
many blue-chip growth company: (1)
web site traffic: (1)
social networking site: (1)
several web site: (1)
prominent u.s. search engine: (1)
any competitor: (1)
educational institution: (1)
current technology: (1)
companies: (1)
the near future company: (1)
any major technology company: (1)
silicon valley corporation: (1)
western site: (1)
deep-pocketed online giant: (1)
an independent internet provider: (1)
this public code: (1)
web site: (1)
large-scale site: (1)
technology-based application: (1)
internet search tool: (1)
information technology: (1)
popular internet search engine: (1)
subject directory: (1)
such search service: (1)
external search tool: (1)
standard search tool: (1)
high-technology firm: (1)
advance: (1)
most portal: (1)
search engine company: (1)
other video search service: (1)
listing vendor: (1)
any search engine: (1)
search service: (1)
feature: (1)
popular internet search service: (1)
available online: (1)
the bandwagon: (1)
successful case: (1)
the newer search engine: (1)
consumer brand: (1)
a paid-placement market: (1)
auction marketplace: (1)
prominent site: (1)
non-overture source: (1)
choice: (1)
local search: (1)
ad-serving system: (1)
other news aggregator: (1)
successful player: (1)
some major player: (1)
the big gun: (1)
the spider-type engine: (1)
several us technology company: (1)
reputable company: (1)
the major search engine: (1)
general web search engine: (1)
american corporation: (1)
smart competitor: (1)
e-mail account: (1)
the information retrieval system: (1)
client: (1)
other contender: (1)
search site: (1)
site: (1)
particular search engine: (1)
yahoo: (1)
news search engine: (1)
a specialist: (1)
behemoth: (1)
new player: (1)
competitor: (1)
many web service: (1)
success story: (1)
multiple search engine: (1)
major search property: (1)
all standard search results technology: (1)
online advertisement auction: (1)
large company: (1)
the web company: (1)
software company: (1)
personal protective equipment: (1)
everyone: (1)
online advertiser: (1)
corporate responsibility: (1)
various industrial partner: (1)
a sophisticated search engine: (1)
web mail service: (1)
major internet search engine: (1)
organization: (1)
technological giant: (1)
commercial search engine: (1)
search system: (1)
a commercial third party: (1)
commercial web site: (1)
blog search engine: (1)
general portal: (1)
related stock price: (1)
web-based resource: (1)
agent: (1)
vanilla indexer: (1)
social media website: (1)
appliance: (1)
decision: (1)
available source: (1)
informaiton: (1)
powerful firm: (1)
several other internet company: (1)
provider: (1)
innovator: (1)
corporate partner: (1)
meta-search engine: (1)
a world wide web search engine: (1)
available search engine: (1)
a service: (1)
commercial phenomenon: (1)
major search engine: (1)
voice service: (1)
marked-up data: (1)
major vendor: (1)
an important feature: (1)
other map: (1)
web-service giant: (1)
other halo-effect specification: (1)
search-engine business: (1)
web search tool: (1)
many search engine: (1)
indexing service: (1)
any web site: (1)
```