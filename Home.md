# A Generator of SOAP-formated Notes for Major Depressive Disorders

## Introduction

The objective of this project is to generate synthetic SOAP-formatted notes that follow the structure and expected content of the actual notes for the mental disorders associated with the suicide risk. 

## Background

## Approach 

### Simple Generation from Template Text, and Randomly Selected Templated Values

Develop the foundation of the note content by using [this](https://github.com/ebegoli/SynthNotes/wiki/References#templates) material as a template.  

### Generation of Narrative from Examples and with Consistent Random Values

The objective is to have some generic text and make it a little bit more customizable
For example:  
  

Subjective narrative is some statement from the patient. This can be, for now, random, English text taken from examples.   

Objective narrative should read something like:  
“The patient is $age old $gender, and suffers from $condition. This is $(his|her) $(ordinal) visit.”  
  

https://www.unodc.org/ddt-training/treatment/VOLUME%20A/Volume%20A%20-%20Module%203/3.Clinical%20Forms/5.Workshop_Handout_SOAP_Note.pdf   

Where age, gender and condition are consistent across the note.  
  

For now, we can copy paste some text from here and use it randomly to improve the variability (where multiple examples, search for depression or PTSD):  
http://www.unm.edu/~clinic/Procedures/Forms/soap%20notes.pdf  
https://www.scribd.com/document/176828204/Sample-Mental-Health-Progress-Note  
http://www.soapnoteexample.com/sample-soap-note/  
http://www.become-an-effective-psychotherapist.com/Clinical-Case-Notes.html  
http://www.nekosmuse.com/soap.pdf  
https://images.template.net/wp-content/uploads/2015/12/17103057/Medicine-Soap-Note-PDF-Free-Download.pdf  

### Modeling of the Disease, Patient, and Physician Characteristics

### Generation and Validation with Actual Notes 

## Results

## References
See: [References](References)