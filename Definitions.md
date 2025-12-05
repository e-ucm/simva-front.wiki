# SIMVA
SIMVA infrastructure is an open architecture software  which is composed of several interconnected systems. Among these systems are the unified SSO login system (KeyCloak), the processing queue system (Kafka), and the cloud storage system (Minio). Its architecture is scalable and interoperable with other third-party tools, which enables the delegation of the most critical functionalities to reliable and scalable platforms.

SIMVA front-end is used to integrate the games into the system, create surveys, manage tests, manage users participation in the tests and to track/analyze tests’ data in real-time. This data evolves from users' responses to surveys to full insights and metrics during the whole session which also includes game-play data.

In SIMVA, the user can be a teacher,a student, a researcher or a developer. The roles and permissions in the front-end are categorized into a owner and a participant. Which will be explained later in this document.

# Study
A container in SIMVA front-end web application to encapsulate the data of different tests which comes from different resources. A study consists of one or more tests. Each study has its own owners.

# Test
A container in SIMVA front-end web application to encapsulate the data of several activities.  A test consists of one or more activities (pre-survey, game-play or manual and post-survey) to be undertaken by a group of participants.

# Study Owners 
A SIMVA user who has full access to a particular study.  The owner creates/edits/deletes the tests, and assigns the participants to be involved in each tests. The owners kicks off the tests of a study, tracks and exports the results of all tests.

# Participant
A user (a student for example) whose role is to  undertake the activities such as answering the surveys and playing the games. Each participant can also view her/his own results.

# Activity
An action or set of actions to be performed by participants. This action could be answering surveys (Limesurvey activity), playing serious games (Gameplay activity) or undertaking traditional learning exercises (manual activity).

## Limesurvey activity
A survey-based activity that uses LimeSurvey as service, allowing participants to answer pre and post surveys and enabling the owners to collect data effectively.

## Gameplay activity
The action of playing the serious game where participants game interaction data are collected via the xAPI component (trackers in the code), designed to integrate educational content in an engaging manner.

## Manual Activity
A traditional learning exercise to be undertaken by participants such as reading a book, reading an article, watching a video or any other passive learning task. 

# Manual Completion for Activities
In case a participant completes an activity but its status is not set automatically to "completed" for a reason, there is a button that enables the owner to manually change the status to "completed". It's also possible to manually change the status of an activity to "completed" for all participants at once.

# SIMVA dashboard
Each study contains a visual dashboard with detailed information about tests’ activities. The dashboard demonstrates general information about each activity status showing the percentage of participants completion, progress and result. It also demonstrates a detailed list of the participants, this list shows each participant’s name, completion status, progress status and backup result. While the activity is receiving xAPI data, whether it's  in progress or completed the dashboard is updated correspondingly to the received traces.

For more details : [Data-Dashboard](https://github.com/e-ucm/simva-front/wiki/Data-Dashboard)
