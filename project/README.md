# Customer Support Chatbot with Amazon Bedrock Flows

In this project you will build a customer support chatbot using Amazon Bedrock Flows. The chatbot will handle customers' questions on a fictional website, and will need to handle one of the following types of messages:
* bug reports
* platform related questions that can be answered from FAQ.

# Evaluation Results Observation

The flow was evaluated using Amazon Bedrock Evaluations with an LLM-as-a-judge configuration to measure correctness against the expected ground truth responses.

The evaluation dataset included:

At least one test case for the Bug Report path
At least one test case for the Platform Question path
At least one test case for the Other Request path

After generating the evaluation dataset using generate-eval-dataset.py, the resulting JSONL file was uploaded to S3 and used to create a Bedrock Evaluation job.

Results Summary
The overall correctness score was close to 1.0
All platform questions covered by the FAQ returned exact expected responses
Uncovered platform questions correctly returned the support contact message
Other requests correctly routed to the support contact output
Bug report submissions successfully triggered the agent, collected required details, and created records in the DynamoDB BugReports table