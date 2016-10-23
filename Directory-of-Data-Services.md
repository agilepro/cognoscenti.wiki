Handy list of data services in Weaver

# "T" list operations start with /t/{site}/{workspace}/

* AgentAction.json?aid={id}
* acceptOrDenySite.json
* agendaAdd.json?id={meeting}
* agendaDelete.json?id={id}
* agendaMove.json?src={meeting1}&dest={meeting2}
* agendaUpdate.json?id={meeting}&aid={agenda item}
* createMinutes.json?id={meeting}
* createActionItem.json?id={meeting}&aid={agenda item}
* docsList.json
* docsUpdate.json?did={id}
* emailGeneratorUpdate.json?id={emailid}
* fetchGoal.json?gid={id}
* getGoalHistory.json?gid={id}
* getNoteHistory.json?nid={topic}
* getTopics.json
* labelUpdate.json?op={operation}
* meetingCreate.json
* meetingDelete.json
* meetingUpdate.json?id={meeting}
* noteHtmlUpdate.json?nid={topic}
* personalUpdate.json
* RemoteProfileUpdate.json?act={operation}&address={universalid}
* replaceUsers.json
* roleRequestResolution.json?{magicnumber}
* rolePlayerUpdate.json
* roleUpdate.json?op={operation}
* searchNotes.json
* topicList.json
* topicSubscribe.json
* topicUnsubscribe.json
* updateDecision.json?did={id}
* updateGoal.json?gid={id}
* updateMicroProfile.json
* updateMultiGoal.json
* updateNote.json?nid={topic}
* updateProjectInfo.json
* updateSiteInfo.json




# "API" list operations start with /api/{site}/{workspace}/

* summary.json?lic={validlicense}

# "APU" list operations start with /api/{userkey}/

* user.json?lic={validlicense}


#works anywhere?


* removeMe.json?p={workspaceid}&role={rolename}