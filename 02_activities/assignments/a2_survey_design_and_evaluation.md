# Assignment: Questionnaire Design and Sample Evaluation

## Requirements

The goal of this assignment is to practice developing and evaluating sampling materials.

### Part A - Survey Design:

Select one of the scenarios below and design a survey to meet the need(s) outlined in the prompt.

1.	In two to three sentences, describe the purpose of your survey
2.	Describe your target population, sampling frame, sampling units, and overall sampling strategy.
3.	Write a 5-10 question survey to address your chosen scenario below.

##### Scenarios
1.	You work in the Human Resources Department at a large tech company. Over the past few months, the company has been experiencing a high turnover rate across many of its departments, specifically within the entry- and lower-level positions. The company wishes to understand why this turnover is happening, and what changes need to occur to improve employee satisfaction.
2.	You work for a Canadian national political party during a federal election. Throughout the campaign period, your party has seen relatively high approval ratings, but an opposing party is also polling favorably and may still have a chance to win the election. You are one month away from the election and you want to understand what voters want from your party and its leader in order to maintain your lead and eventually win the election.
3.	You are a student researcher in the sociology department at the University of Toronto. You are working on a research project that concerns the relationship between music taste and age. This involves both comparisons between different people of different ages and comparisons of the same individual at different ages during their lifetime. You wish to understand to what extent age influences music taste, specifically as it relates to perceptions of popular music. Your results will be written into an academic paper that you hope to publish.

### Part B - Survey Evaluation:

For the **Canadian General Social Survey on Giving, Volunteering, and Participating, 2018 (cycle 33)**, conducted by Statistics Canada find any and all available documentation for the data gathered and identify and describe the survey features indicated below.

1. Sample type
2. Sample size
3. Target population
4. Sampling frame
5. Survey mode(s) 
6. Timeline
7. Response rate
8. Weights
9. Data processing
10. Cleaning, imputation, etc
11. Sources of error
12. Limitations, known biases, etc
13. Link to documentation and any additional sources used


# Your Changes

## Part A - Survey Design: 

The number of your chosen topic: `#2`

Describe the purpose of your survey:
```
The purpose of this survey is to understand the priorities, concerns, and expectations of Canadian voters one month before a federal election. The survey will help identify which policy issues matter most to voters, how voters perceive the party and its leader, and what information voters need before making their final voting decision.
```

Describe your target population, sampling frame, sampling units, and observational units:
```
Target population: Eligible Canadian voters aged 18 and older who are able to vote in the upcoming federal election. 

Sampling frame: A national voter contact database, supplemented by random-digit dialing and online survey panels to reach voters who may not already be in the party’s database. 

Sampling units: Individual eligible voters.

Overall sampling strategy: A stratified sampling strategy should be used to ensure representation across key groups such as province/territory, urban/suburban/rural residence, age, gender, language, and past voting behaviour. Within each stratum, respondents can be randomly selected. This would help the survey avoid overrepresenting highly engaged supporters and give a more accurate picture of the broader electorate.
```

Your 5-10 question survey:
```
1. Are you eligible to vote in the upcoming federal election?
2. How likely are you to vote in the upcoming federal election?
3. Which of the following issues is most important to you?
4. What would you most like to hear more about from the party during the rest of the campaign?
5. Which statement best describes your current voting decision?
6. What is the main reason you might change your vote before election day?
7. How confident are you that the party’s leader would make a good prime minister?
8. In your own words, what is one thing you would like the party or its leader to do differently before election day?
```

## Part B - Survey Evaluation:

Identify and describe survey features:
```
Answers are from the Government of Canada website regarding this survey (URL: https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&Id=796234)

Sample type: Survey with cross-sectional design, stratified, rejected sampling.

Sample size: Target of 50,000, 40,000 sent out with a response rate of 41.9% -> ~16,760

Target population: all persons 15 years of age and older living in the ten provinces of Canadam excluding full-time (residing for more than six months) residents of institutions.

Sampling frame: combines landline and cellular telephone numbers from the Census and various administrative sources with Statistics Canada's dwelling frame.

Survey mode(s): an electronic questionnaire or through CATI (computer assisted telephone interviewing).

Timeline: 2018-09-04 to 2018-12-28

Response rate: 41.9%

Weights: "WGHT_PER: This is the basic weighting factor for analysis at the person level, i.e. to calculate estimates of the number of persons (non-institutionalized and aged 15 or over) having one or several given characteristics. In addition to the estimation weights, bootstrap weights have been created for the purpose of design-based variance estimation."

Data processing: "Processing used the SSPE set of generalized processing steps and utilities to allow subject matter and survey support staff to specify and run the processing of the survey in a timely fashion with high quality outputs. It used a structured environment to monitor the processing of data ensuring best practices and harmonized business processes were followed. Edits were performed automatically and manually at various stages of processing at macro and micro levels. They included family, consistency and flow edits. Family relationships were checked to ensure the integrity of matrix data. A series of checks were done to ensure the consistency of survey data. An example was to check the respondent age against the respondent birth date. Flow edits were used to ensure respondents followed the correct path and fix off-path situations. Error detection was done through edits programmed into the CATI system. The CATI data capture program allowed a valid range of codes for each question and built-in edits, and automatically follows the flow of the questionnaire. All survey records were subjected to computer edits throughout the course of the interview. The CATI system principally edited the flow of the questionnaire and identified out of range values. As a result, such problems were immediately resolved with the respondent. If the interviewer was unable to correctly resolve the detected errors, the interviewer bypassed the edit and forwarded the data to head office for resolution. All interviewer comments were reviewed and taken into account by head office editing. Head office performed the same checks as the CATI system as well as the more detailed edits discussed previously."

Cleaning, imputation, etc: "Except in a few cases, all imputations were made using donor records selected through a score function. Certain characteristics on each record with item or partial non response (also called a recipient record) were compared with the characteristics on all donor records. When a characteristic was the same on the donor record and the recipient record, the donor's score increased. The donor record with the highest score was deemed the "nearest" donor and was chosen to fill in the missing information of the non respondent. If more than one donor record had the highest score, one record was randomly selected. The pool of donor records was made up in such a way that the imputed value assigned to the recipient, in conjunction with other non imputed items from the recipient, would still pass the edits. Where donor imputation could not be used, mean imputation among a pool of donors was used. Imputation was carried out in nine steps. The first step consisted of imputing personal income and family income. The next three steps involved imputing the formal volunteering variables in the master file. Steps five and six were imputing the informal volunteering variables in the master file. Finally, the last three steps involved imputing variables in the donation file and the solicitation methods in the master file. In 2018, personal income questions were not asked in the survey. Income information was obtained by linking to the tax data of respondents who had not objected to the linkage. Personal income data were obtained from the 2017 T1FF for 81.9% of respondents. Missing information for other respondents was imputed. As in the 2017 GSS, family income (obtained through direct linkage with a variable from the T1FF that corresponds with census family income) was used for the 2018 GSS instead of household income. Overall, a value for family income was obtained for 81.7% of households. Missing information for the other respondents was imputed. The GVP imputation process worked well and helped to fill incomplete responses with the experience of other respondents with similar or identical characteristics. This adds to the number of units used in any analysis performed by researchers."

Sources of error: sampling error, non-sampling errors (coverage, non-response, response, processing)

Limitations, known biases, etc: The errors mentioned above provide the survey's limitations and biases. (1) Sampling and non-sampling errors could occur because the data is based on a sample of individuals rather than a complete census, though a bootstrap weighting was used to estimate sampling variability. (2) Coverage error could occur from the lack of households without telephones. (3) Non-response bias could occur with the response rate of 41.9%.

Link to documentation and any additional sources used: https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&Id=796234
```

## Rubric

-	All required components are present and complete **Complete / Incomplete**
-	Choice of sampling strategy for Part A is justified and related to survey purpose **Complete / Incomplete**
-	Information for Part B is complete and correct **Complete / Incomplete**

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 09 February 2026`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (a2_survey_design_and_evaluation.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/sampling/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [x] Create a branch called `assignment-2`.
- [x] Ensure that the repository is public.
- [x] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [x] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via the help channel in Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
