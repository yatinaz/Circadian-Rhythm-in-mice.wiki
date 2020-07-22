### To classify based on session time
`acquisition.Session.proj(session_time='TIME(session_start_time)') & 'session_time > "15:00:00"'`

### To combine attributes of interest
`(acquisition.Session.proj(session_time='TIME(session_start_time)') & 'session_time > "15:00:00"') * (subject.Subject.proj('subject_nickname','sex'))`

`(acquisition.Session.proj(session_time='TIME(session_start_time)') & 'session_time > "15:00:00"'  & 'session_time < "17:00:00"')`

(acquisition.Session.proj(session_time='TIME(session_start_time)') & 'session_time > "15:00:00"'  & 'session_time < "15:30:00"') * (subject.Subject.proj('subject_nickname','sex'))