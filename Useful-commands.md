

SQL - Cancel everything running or waiting to run

`update batches set state = 4 where state = 0 or state = 1;`

Delete remote staging branches

`REMOTE="origin" && MASTER="master" git branch -r |grep staging |  grep "^  ${REMOTE}/" | sed "s|^  ${REMOTE}/|:|" | grep -v "^:HEAD" | grep -v "^:${MASTER}$" | xargs git push ${REMOTE}`


