---
aliases: 
lastname: 
firstname: 
urn: 
age: 
hospital: 
consultant: 
pc: 
primary-issue: 
tags: admissions
handover: {{date:YYYY-MM-DD}}T{{time}}
seen:
acuity:
---

```dataview
TABLE WITHOUT ID handover AS "Handover", urn AS "URN", join(list(upper(lastname),firstname)) AS "Name", pc AS "Presenting Complaints Story", primary-issue AS "Provisional", seen AS "Time Seen"
WHERE file = this.file
```

# MEDICAL REVIEW

```dataview
TABLE WITHOUT ID age AS "", consultant AS "Admitting Team"
WHERE file = this.file
```

```dataview
TABLE WITHOUT ID  pc AS "Referred as"
WHERE file = this.file
```

<!-- Referred as: -->
<!-- handover -->

## BACKGROUND  

  
SUBSTANCES: 

### CFS 
SOCIAL/SERVICES:  

### MEDICATIONS


## HOPC

## OBSERVATIONS





### INVESTIGATIONS  

<!-- Blood Results  -->

<!-- Orifice Results -->

<!--  X-radiation Results  -->

<!--  ECG  -->

<!--  ECG  -->

<!-- Special Testing  -->  

## IMPRESSION


### PLAN

```dataview
TABLE WITHOUT ID consultant AS "Admit To" 
WHERE file = this.file
```

1. <!-- Resus -->
	1. <!-- A:  steroid, bronchodilator -->
	2. <!-- B:  supp oxygen aim for % -->  
	3. <!-- C:  IVFT, IDC -->
	4. <!-- D:  Dextrose  -->
	5. <!-- E:  blankets, bath, etc -->
2. <!-- Treat --> 
     1. <!-- Antibiotics -->
     1. <!-- Antiplatelet/Anticoagulation -->
     1. <!-- Reduction/Direct Closure -->
3. VTE prophylaxis  
4. <!-- Supportive -->
     1. <!-- Analgesia -->
     1. <!-- Aperients -->
     1. <!-- E+D as T/IVFT/Encourage PO/NBM -->
5. <!-- further investigations: -->  
     1. <!--Bloods-->
     1. <!--Orifices-->
     1. <!--X-radiation--> 
     1. <!--ECG-->
     1. <!--Special testing--> 
6. Re-evaluation 
7. <!-- Escalation plan --> 
	1. [ ] ARP completed  
	2. <!-- If deterioration -->
	3. <!-- signs for escalation -->
8. <!-- Referrals --> 
	1. <!-- Other Specialities -->
	2. <!-- Allied Health -->

***