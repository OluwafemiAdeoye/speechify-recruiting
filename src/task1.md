# General QA Questions
**Question 1:** What are the key responsibilities of a QA Engineer in the software development lifecycle?
**Answer 1:** Ensure the product/feature meets the specification of the requirment document.
              Ensure the product/feature meets best practise and a good user experience.
              Ensure the product is shipped without bugs that impact user experience(s)

**Question 2:** What do you think is more important for QA: finding bugs or preventing bugs? Why?
**Answer 2:** Preventing bugs.
              Preventing a bug saves cost of fixing. When a bug is caught during analysis phase, the cost of fixing during test cycle is removed/reduced.

**Question 3:** You find a critical bug on the day of a release. What steps would you take?
**Answer 3:** Create a ticket with the neccessary details for the dev (BE/FE) to reproduce and fix.
              Inform the DEv, Product Owner, and Scrum Master (The team should be in the know and the release should be paused till the bug is fixed)

**Question 4:** What would you do if you found a requirement that was unclear or incomplete during testing?
**Answer 4:** Clarify with the Product Owner. Engage the Scrum Master/Devs (Basically anyone on the team that can help clarify the ambiguity/unclear part.)

**Question 5:** How would you manage testing if the development team delivers a feature at the last minute?
**Answer 5:** Test the MVPs of the feature based on advisory of the Product team.
              Prioritise key functionalities.

**Question 6:** What is exploratory testing, and when is it most useful?
**Answer 6:** Exploratory testing is a type of test carried out on a product without having a full background knowledge of how/what the product is. The QA is basically acting outside the team that had the            knowledge of how the solution was conceived and developed.
              It is most useful for cases when the team needs an ouside eye feedback on a product.

**Question 7:** What is regression testing, and how do you decide what areas to cover during regression testing?
**Answer 7:** Regression test is a type of test carried out to ensure a new feature does not break existing feature.
              Decison is mostly based on test scripts that have been =drafted focusng on the MVPs and core functionalities fo the solution.

**Question 8:** What is a test case, and what details should a good test case include?
**Answer 8:** A test case is a document that describes how t perfor a particular test scenario. It should contain th feature in test, the steps, prerequisite,expected result, actual result, platform status           of test.

**Question 9:** Have you ever worked with tools for managing test documentation? Which ones, and how did you use them?
**Answer 9:** Yes, Jira, TestRail, Confluence.
              Jira is a Project Management board that helps manage the overview of the project. Tickets are created and assigned to individuals with a status progression.
              TestRail is a test management tool for QAs to manage their test cases.
              Confluence is used for project documentation (A wiki page that store information about things that needs to be documented)

**Question 10:** What should be included in a QA test report?
**Answer 10:** Test coverage, % of passed test, % of failed test, % of ignored test, summary of test, conclusion drawn from the report

**Question 11:** How do you handle situations where a developer disagrees with a defect you've reported?
**Answer 11:** Invite the Product team to decide if it's something to be considered fixing. Ideally a bug report should contain everything needed for a dev to see reason as to why it need to be fixed.

**Question 12:** How do you ensure that stakeholders understand the risk of releasing software with open defects?
**Answer 12:** Via the test report. And doing a demo with the consequences of a defect and how it affect the user journey.

**Question 13:** How do you decide the severity and priority of a defect?
**Answer 13:** This is determined by the impact it has on the user experience/flow

**Question 14:** You are tasked with providing a report of testing progress for a release. What would your report include?
**Answer 14:** Current stage of test, % completion,open items yet to test.

# API Testing Questions

**Question 15:** What is the difference between REST APIs and SOAP APIs?
**Answer 15:** Restful APIs uses a JSON data model to communicat and are more structed in terms of response data compatred to the SOAP

**Question 16:** What is the significance of HTTP methods like GET, POST, PUT, and DELETE in REST APIs?
**Answer 16:** GET - Pull data from the server, POST - Sends data to the server, PUT - Update an exosting detail in the server, DELETE - Removes an existing detail in the server

**Question 17:** What tools have you used for API testing (e.g., Postman, Swagger, JMeter)? Which one do you prefer, and why?
**Answer 17:** Postman, Swagger, Apidog. I currently prefer postman cause I am able to automate the APIs within the collection. Apidog is a new tool I just picked am and getting familiar with due to some lags I have experienced on Postman

**Question 18:** What's your experience with manual testing?
**Answer 18:** It's a test that requires human intervention to perform functional & non functional tests.

**Question 19:** How do you test the integration of an SDK with an application?
**Answer 19:** I have not had major tests on SDKs. But if I was to do that, I would still follow the flow of happy path and negative scenarios. And then do some reading on things to lookout for when testing SDKs

**Question 20:** Imagine you receive a 401 Unauthorized response during testing. What steps would you take to troubleshoot?
**Answer 20:** Check if I have parsed the right auth method or if the auth is still valid

**Question 21:** What are status codes (e.g., 200, 400, 500) in an API response?
**Answer 21:** 200 is a success call to the server. 400 is a bad request from client status, 500 variants are server based error status.

# Technical Experience

**Question 22:** What is your experience in mobile / web app testing?
**Answer 22:** I have 6 years of experience testing mobile and web application across all platforms. Covering industries like Fintechs, Finance/Banking, Insurance, E-Commerce, Real Estate.

**Question 23:** Which programming languages have you worked with?
**Answer 23:** I use Java for my automation framework. Javascript is the langauge for writing tests in Postman
