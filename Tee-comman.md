The tee command is normally used to split the output of a program so that it can be both displayed and saved in a file. The command can be used to capture intermediate output before the data is altered by another command or program.

echo "byun le" | tee -a note.log 
=> append to "byun le" to note.log

echo "byun le" | tee -a note.log 
=> override "byun le" to note.log


