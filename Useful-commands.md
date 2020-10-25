

SQL - Cancel everything running or waiting to run

update batches set state = 4 where state = 0 or state = 1;

