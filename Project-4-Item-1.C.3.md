# FairLens AI
## 0: Company Summary
FairLens AI helps small businesses check whether their AI tools are fair and safe. It tests hiring
systems, chatbots, and other AI tools for bias, privacy risks, and harmful results. Businesses
receive reports explaining problems and possible improvements. Our customers are small
business owners and managers. Other affected people include employees, job applicants,
customers, and developers. For example, a hiring AI could unfairly reject qualified applicants.
FairLens processes sensitive information on the business’s computers. Approved testing
information may be processed in the business’s approved cloud servers. Reports are stored in the
cloud without any unnecessary personal information and can only be accessed by authorized
users.
## 1: ONE Objective and Key Result
The objective of FairLens AI within the first year is to develop a trustworthy, audited AI auditing
system, detecting 90%+ of bias cases within a test suite of known bias cases while limiting false
positives to 10% or less. Within that report will be a thorough explanation of the methods,
results, and limits of FairLens AI. Our customers are small businesses using AI for hiring,
customer service, and other decisions. . The business owners are of various ages, races, genders
and incomes and are spending varying amounts of money. Other stakeholders include employees
and job applicants at the businesses, customers, AI developers, FairLens AI, government
regulators and organizations that protect the rights of individuals. For example, if FairLens AI
fails to detect bias in a chatbot, customers of that business will receive incorrect answers, the
business will quickly lose trust and the AI developer will have to fix the problem. Likewise,
government and rights organizations are interested in avoiding and preventing discrimination.
## 2: Metrics with Experimentation
We will create a benchmark test suite containing 200 cases: 100 with known bias and 100
without bias. These cases will include chatbots and AI hiring systems. Many of these cases will
be chatbots and/or AI-based hiring tools. For example, a chatbot might provide differing service
to customers of different genders. If FairLens AI can detect at least 90 of these 100 cases with
bias then we will have met our first goal. For the metric of keeping false positives at 10% or
below for the 100 unbiased test cases, we will count the number of false reports (e.g. 8 out of 100
reports would mean 8% false positive reports). We will improve the system and retest as soon as
the rate of false reports goes above 10%. We will compare the results of FairLens AI to an
independent audit by human experts of 50 systems run by real clients, with their permission. We
will go through the cases where there is disagreement with the experts to determine possible
errors. For our third metric we will publish an annual report by the end of Year 1, which will
contain the detection rates and false positives of FairLens AI, the methods we used for testing,
and the limitations of the system.
## 3: Ethical Impact(s)/Issue(s)
One major ethical issue for FairLens AI is that our system might fail to identify bias in another
company's AI tools. For example, a chatbot might give unfair answers to customers who speak
different languages. A business may believe their system is fair if FairLens AI fails to catch this.
It’s also possible that FairLens AI could identify false positives which a business would spend a
lot of money fixing up errors that don’t exist. This is especially true if FairLens AI itself contains
bias in its testing framework, and therefore it only sufficiently tests people that FairLens AI
considers to be in a certain group of people.
Another real-world case is State v. Loomis (2016), where a Wisconsin court was considering
sentence for a defendant with the help of a COMPAS risk assessment tool. Although the system
had come up with a risk score for Loomis, he was not able to learn the details behind the score.
Eventually, the Wisconsin Supreme Court said “risk assessment tools must be constantly
monitored and re-normed for accuracy due to changing populations and subpopulations” [1]. As
mentioned earlier, this is why FairLens AI needs to be tested repeatedly and have clear
limitations stated.
Expected Ethical Impact Risk Table
### Expected Ethical Impact Risk Table

| Stakeholder | Financial | Privacy | Conflicting Interest | Violation of Rights |
|---|---|---|---|---|
| Small business owners | High | Mid | High | Mid |
| Employees | Mid | High | Mid | High |
| Job applicants | High | High | Mid | High |
| Customers | Mid | High | Mid | High |
| AI developers | Mid | Mid | High | Mid |
| FairLens AI | High | Mid | High | Mid |
| Government regulators | Low | Low | Mid | Mid |
| Rights protection organizations | Low | Low | Mid | Mid |


Small business owners: Financial risk – loss of money due to incorrect audit results; Privacy risk
– business data exposure; Conflicting interest risk – business owner’s interest in getting positive
audit results; Rights risk – audit results inaccuracy may lead to unfair treatment.
Financial risk for Employees: Mid. This risk description addresses potential unfair treatment in
terms of promotions. Privacy risk for Employees: High. This risk description addresses the
possibility that employees’ personal data will be used as part of the auditing activity. Conflicting
interests risk for Employees: Mid. The interests of the employer may conflict with those of the
employee. Rights risk for Employees: High. The risk description addresses the potential for
unfair treatment of employees and discrimination.
Job applicants: Financial risk is high. Privacy risk is high because hiring systems are likely to
test applicants with personal information about themselves. Conflicting interest risk is moderate
because employers have an interest to complete audits as quickly as possible. Rights risk is high
because the use of biased AI in hiring processes could lead to discriminatory decisions against
job applicants.
Customers: Here again, financial risk and privacy risk for customers are in the middle because
they would have to suffer from a wrong decision by the AI system or from the disclosure of their
personal data. The other risks for customers even have higher scores because they can suffer
from unfair treatment by a company.
Developer - Financial risk is of medium severity because AI Reports generated by incorrect
processes could require additional time and work by the developer. Privacy risk is of medium
severity because information used for testing AI Reports could be exposed. Conflicting interest
risk is of high severity because the interest of the developer to get his product audited through
FairLens to get paid for it could lead to FairLens being positioned in a wrong way. Rights risk is
of medium severity because problems with AI Reports ignored by the developer could severely
harm users.
FairLens AI: Financial risk is high because audits could result in losing customers. Privacy risk
is mid because reports that are stored by FairLens could be exposed. Conflicting interest risk is
high because companies that pay for the audits could later pressure FairLens to change results for
that client. Rights risk is mid because results of inaccurate audits could contribute to
discrimination of certain groups of people.
Government regulators: Financial risk is negligible since audits will typically be provided free of
charge. Data provided for testing purposes will typically be non-sensitive and therefore will not
create significant privacy risk. As has been said before, conflicting interest may arise between
the goal of the auditor to be innovative and the goal of government to ensure public safety. In
such a case there is some risk of rights being undermined.
Rights protection organizations: Financial and privacy risks are small because such organizations
are not typically customers or data providers. The risk of conflicting interests is medium because
businesses may claim that their AI systems are fair. The risk of rights violations is medium
because auditing errors can make it harder to protect rights of affected individuals.
## 4: Ethical Safeguards
To reduce ethical risks, FairLens AI will regularly test its system using data from different ages,
genders, and backgrounds. This system can be reviewed by independent external AI experts and
also by ethics specialists. These people could be found via universities or professional bodies, for
example via ACM [2]. To implement the necessary FairLens safeguards, for example, we would
test various AI systems on examples containing bias as well as on examples not containing any
bias. Our developers will correct any mistakes the system makes and continue to test it. In the
meantime, private data will be strictly protected. Also, in every audit report, we will explain the
system’s limitations. These measures are based on the NIST AI Risk Management Framework
[3]. We will assess the level to which FairLens audit results identify greater than 90% of the bias
cases and are false positive less than 10% of the time for known bias cases, compare against
expert review of 50 real client systems, and provide an annual report detailing our results and
progress along the way.
## 5: References
[1] Wisconsin Supreme Court. (2016). State v. Loomis, 2016 WI 68.
https://law.justia.com/cases/wisconsin/supreme-court/2016/2015ap000157-cr.html
[2] Association for Computing Machinery. (2018). ACM Code of Ethics and Professional
Conduct. https://www.acm.org/code-of-ethics
[3] National Institute of Standards and Technology. (2023). Artificial Intelligence Risk
Management Framework (AI RMF 1.0). https://doi.org/10.6028/NIST.AI.100-