### To classify based on session time
`acquisition.Session.proj(session_time='TIME(session_start_time)') & 'session_time > "15:00:00"'`

### To combine attributes of interest
`(acquisition.Session.proj(session_time='TIME(session_start_time)') & 'session_time > "15:00:00"') * (subject.Subject.proj('subject_nickname','sex'))`

`(acquisition.Session.proj(session_time='TIME(session_start_time)') & 'session_time > "15:00:00"'  & 'session_time < "17:00:00"')`

`(acquisition.Session.proj(session_time='TIME(session_start_time)') & 'session_time > "15:00:00"'  & 'session_time < "15:30:00"') * (subject.Subject.proj('subject_nickname','sex'))`

### Combining schemas to perform computation on their attributes
_Finding age of the mouse when performing session_

`q = subject.Subject * acquisition.Session` Getting dob and session date in one query\
`q_with_age = q.proj(age='DATEDIFF(session_start_time, subject_birth_date)')`\
`q_with_age`

### Finding total number of sessions and filtering the subjects based on it
`num_session = (subject.Subject.aggr(acquisition.Session, 'subject_nickname', n='count(*)'))`\
`num_session & 'n > "40"'`

