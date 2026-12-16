# System Commands May-2024 End Term Set 1

## Question 1 (bash) [MCQ] [8]

A function called `file_check` which takes a file name as an argument and tests if the file has two fields separated by a colon (`:`). The first column should have alphabets while the second column should have a hexadecimal code. If the file is correctly formatted, print the file name followed by `PASSED`; otherwise print the file name followed by `FAILED`. From the following options choose the one which will achieve that.

Note: The passed file path is valid and the minimum hexadecimal characters on second field is 8.

(a)

```bash
#!/bin/bash

file_check() {
    filename="$1"
    var=True
    while IFS=: read -r field1 field2; do
        if [[ $field1 =~ [a-zA-Z]+ ]] && [[ $field2 =~ [0-9a-fA-F]{8} ]]; then
            continue
        else
            var=False
            break
        fi
    done < "$filename"

    if [[ $var == "True" ]]; then
        echo "$filename PASSED"
    else
        echo "$filename FAILED"
    fi
}
```

(b)

```bash
#!/bin/bash

file_check() {
    filename="$1"
    var=True
    while IFS=: read -r field1 field2; do
        if [[ $field1 =~ [a-zA-Z]+ ]] && [[ $field2 =~ [0-9a-fA-F]{8} ]]; then
            break
        else
            var=False
            continue
        fi
    done < "$filename"

    if [[ $var == "True" ]]; then
        echo "$filename PASSED"
    else
        echo "$filename FAILED"
    fi
}
```

(c)

```bash
#!/bin/bash

file_check() {
    filename="$1"
    var=False
    while IFS=: read -r field1 field2; do
        if ! [[ $field1 =~ [a-zA-Z]+ ]] && [[ $field2 =~ [0-9a-fA-F]{8} ]]; then
            var=True
            break
        fi
    done < "$filename"

    if [[ $var == "True" ]]; then
        echo "$filename FAILED"
    else
        echo "$filename PASSED"
    fi
}
```

(d)

```bash
#!/bin/bash

file_check() {
    filename="$1"
    var=False
    while IFS=: read -r field1 field2; do
        if ! [[ $field1 =~ [a-zA-Z]+ ]] && [[ $field2 =~ [0-9a-fA-F]{8} ]]; then
            var=True
            continue
        fi
    done < "$filename"

    if [[ $var == "True" ]]; then
        echo "$filename FAILED"
    else
        echo "$filename PASSED"
    fi
}
```

### Answer

(a)

### Explanation

- (a) - The function reads the input file line-by-line, splitting it using `:` (colon) as the field separator and checks if -
   - the first field contains at least one alphabet using the regex `[a-zA-Z]+` 
   - the second field contains at least 8 consecutive hexadecimal characters using `[0-9a-fA-F]{8}`. However, both fields may contain extra characters as the regex is not bounded by `^` and `$`.
   - If both conditions are satisfied, `continue` moves to the next line in the file and keeps checking. If either condition is not satisfied, the script executes the else block, sets var to `False` and breaks out of the while loop. Hence, the correct option.
- (b) - The break and continue statements are reversed. The loop stops immediately when it encounters a valid line, without checking the remaining lines. If an invalid line is encountered first, var is set to `False`. However, if a valid line is encountered before an invalid one, var remains `True` and subsequent lines are not checked as the loop ends due to `break`. Therefore, a file containing an invalid line after a valid line can be incorrectly marked as `PASSED`. 
- (c) - The `!` operator reverses the first condition only. It checks if the first field doesn't contain any alphabets and the second field contains at least 8 hexadecimal characters. Therefore, var is set to `True` if the first field doesn't contain alphabets, but lines with invalid second field go undetected. 
- (d) - It has the same issue as option (c). Additionally, it uses continue, so the script keeps checking until the end of the file even after setting var to `True`.  

---

## Question 2 (awk) [MCQ] [8]

Which of the following `awk` commands will display the contents of `data.txt` with each line's length prepended at the start of the line?

**Hint:**
```text
length([s])
    Return the length of the string s, or the length of $0 if s is not supplied. As a non-standard extension, with an array argument, length() returns the number of elements in the array.
```

(a)

```bash
awk '{print $0, length}' data.txt
```

(b)

```bash
awk '{print $1, length($0)}' data.txt
```

(c)

```bash
awk '{print length($0), $0}' data.txt
```

(d)

```bash
awk '{print $0, length($0)}' data.txt
```

### Answer

(c)

### Explanation

- (a) prints the line first, followed by its length, which is the wrong order.
- (b) prints the first field (`$1`) not the full line followed by the line length `length($0)`.
- (c) `awk '{print length($0), $0}' data.txt` prints the length of the line using the `length()` function, followed by the full line. So, this is the correct option.
- (d) reverses the order, prints the line followed by its length.

---

## Question 3 (bash) [MCQ] [8]

Consider the following script:

```bash
#!/bin/bash
numbers=(2 4 6 8 10)
numbers+=("12")
unset 'numbers[1]'
echo "${numbers[@]}"
```

What will be the output of the script?

(a)

```text
2 4 6 8 10 12
```

(b)

```text
2 6 8 10 12
```

(c)

```text
2 4 6 8 12
```

(d)

```text
2 6 8 10
```

### Answer

(b)

### Explanation

The array `numbers` is initialized as `2 4 6 8 10` with `2` positioned at index `0`, `4` positioned at index `1` and so on. `12` is appended to the array at the last position. Using `unset`, the script removes the element at index `1` which is `4`. Finally, it prints the elements of the array using `${numbers[@]}`.

---

## Question 4 (redirection) [MCQ] [8]

Consider the following commands executed sequentially in bash terminal:

```bash
$ ls -l
total 0
-rw-r--r-- 1 user1 user1 0 Aug 13 05:51 itemA
-rw-r--r-- 1 user1 user1 0 Aug 13 05:51 itemB
$ echo "Start of the script" > output.log
$ cat itemC >> output.log
cat: itemC: No such file or directory
$ echo "End of the script" >> output.log
```

What will be the contents of the output.log file at the end of execution?

Options:

(a)

```text
Start of the script
End of the script
```

(b)

```text
Start of the script
cat: itemC: No such file or directory
End of the script
```

(c)

```text
Start of the script
```

(d)

```text
The output.log will be empty
```

### Answer

(a)

### Explanation

- The `>` or `>>` redirection operator creates a new file if it doesn't exist. If a file exists, `>` overwrites the entire file with the standard output of the command and `>>` appends standard output to the existing file. In both cases, only standard output is redirected to the file; standard error is printed on the terminal.

- Using `>`, the output of echo `Start of the script` is redirected to the file named `output.log`. The cat command doesn't append anything as standard error is printed on the terminal. Finally, using the last echo command, `>>` appends `End of the script` to `output.log`.

---

## Question 5 (bash) [MCQ] [8]

Select the command that kills the process not owned by the user root and consumes the maximum CPU time. Assume you have the permission to kill any process.

**Hint:**
- The 10th column of the output of `ps aux` command (TIME) contains the total CPU time used by the process.
- The `ps aux` command can list all the processes owned by all the users.

**Sample Output:**

```bash
$ ps aux | head -5   # get the first 5 lines
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root         1  0.0  0.1  21416 13004 ?        Ss   11:26   0:00 /sbin/init
root         2  0.0  0.0      0     0 ?        S    11:26   0:00 [kthreadd]
root         3  0.0  0.0      0     0 ?        S    11:26   0:00 [pool_workqueue_release]
priya     2336  0.0  0.0  11396  2744 tty1     S+   11:29   0:00 cat


$ ps aux | head -5 | sort -k2,2 -rn   # sorted by second column in reverse order
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
priya     2336  0.0  0.0  11396  2744 tty1     S+   11:29   0:00 cat
root         3  0.0  0.0      0     0 ?        S    11:26   0:00 [pool_workqueue_release]
root         2  0.0  0.0      0     0 ?        S    11:26   0:00 [kthreadd]
root         1  0.0  0.1  21416 13004 ?        Ss   11:26   0:00 /sbin/init
```

(a)

```bash
kill $(
    ps aux |
    head -1 |
    sort -k10,10 -r |
    grep -v '^root\b' |
    sed 1d |
    awk '{print $2}'
)
```

(b)

```bash
kill $(
    ps aux |
    sed 1d |
    sort -k10,10 -rn |
    grep -v '^root\b' |
    head -1 |
    awk '{print $2}'
)
```

(c)

```bash
kill $(
    ps aux |
    sed 1d |
    sort -k10,10 -r |
    grep -v '^root\b' |
    head -1 |
    awk '{print $2}'
)
```

(d)

```bash
kill $(
    ps aux |
    grep -v '^root\b' |
    sort -k10,10 -rn |
    sed 1d |
    awk '{print $2}' |
    head -1
)
```

### Answer

None of the above

### Explanation

- (a) - `head -1` takes only the header line, so the actual process list is lost
- (b) - Incorrect because -
  - `sed 1d` deletes the header
  - sorted by TIME `-k10,10` indicates sort by 10th column 
  - `grep -v '^root\b'` removes root-owned processes
  - `head -1` picks the top one
  - `awk '{print $2}'` extracts PID & prints it. 
  - Here, `-rn` performs numeric sorting in reverse order. But `sort -n` only uses digits before the colon for comparing. For example, values like `0:33`, `0:02` and `0:01` all have the same numeric value (`0`). When all sort keys are equal, it falls back to comparing the entire lines, which may or may not produce the correct order. Therefore, it cannot reliably identify the process with the maximum CPU time.
- (c) - This option is incorrect because, without `-n`, `sort` performs lexicographical sorting. For example, time duration like `2:30` will get placed above `10:21` in reverse order, even though `10:21` represents the longer duration.
- (d) - Header line is not removed before sorting, so header also gets sorted into the list. Then, `sed 1d` deletes the first row after sorting, which may accidentally delete a valid process instead of the header.

---

## Question 6 (sed) [MCQ] [8]

Which of the following commands will replace the word Alice with Rabbit for the range of lines starting from 5 to 25?
Options:

(a)

```bash
sed '5~25 s/Alice/Rabbit/' file.txt
```

(b)

```bash
sed '5-25 s/Alice/Rabbit/' file.txt
```

(c)

```bash
sed '5,25 s/Alice/Rabbit/' file.txt
```

(d)

```bash
sed '5 s/Alice/Rabbit/; 25 s/Alice/Rabbit/' file.txt
```

### Answer

(c)

### Explanation

In sed, the `s` substitution command replaces only the first occurrence of the pattern without the `g` (global) flag. 

- (a) selects every 25th line starting from line 5. `~` indicates a jump of 25 lines. It selects lines 5, 30, 55, etc.
- (b) is invalid as `5-25` is not a valid address or range.
- (c) replaces `Alice` with `Rabbit` using the `s` substitute command. 5,25 selects all lines from line 5 till line 25. So, it is the correct option
- (d) will change only the 5th and the 25th line individually and prints all lines

---

## Question 7 (bash) [MSQ] [8]

The contents of the current working directory are as follows:
```bash
$ ls -R
.:
folder1 folder2

./folder1:
itemA itemB itemC itemD

./folder2:
itemC itemD itemE itemF
```

After running the following script, which files will be moved from folder1 to folder2?

```bash
cd folder1
for item in *; do
if ls ../folder2 | grep -q $item; then
    mv $item ../folder2
fi
done
```

Options:

(a)

```text
itemA
```

(b)

```text
itemB
```

(c)

```text
itemC
```

(d)

```text
itemD
```

(e)

```text
itemE
```

(f)

```text
itemF
```

### Answer

(c), (d)

### Explanation

The script checks each file in folder1 and moves it to folder2, only if a file with the same name already exists in folder2. Since `itemC` and `itemD` are common to both folders, they will be moved.

- `for item in *` - Iterates over all files in folder1: `itemA, itemB, itemC, itemD`
- `ls ../folder2 | grep -q $item` - Checks whether the output of `ls` contains a line matching `$item`. The `-q` flag in `grep` prints no output and returns success or failure (exit code: 0 - success, 1 - failure).
- `mv $item ../folder2` moves it from folder1 to folder2.

---

## Question 8 (bash, sed, awk) [MSQ] [8]

You have the following text in a file named input.txt:

**Input.txt:**

```text
apple pie
banana bread
cherry tart
apple turnover
banana muffin
cherry pie
```

Which of the following commands will print only the lines containing the word "apple" from the file input.txt ? (Select all that apply):

(a)

```bash
grep 'apple' input.txt
```

(b)

```bash
sed -n '/apple/p' input.txt
```

(c)

```bash
awk '/apple/ {print $0}' input.txt
```

(d)

```bash
awk '{if ($0 ~ /apple/) print $1}' input.txt
```

(e)

```bash
sed 's/apple/fruit/' input.txt
```

### Answer

(a), (b), (c)

### Explanation

- (a) - `grep` performs pattern matching and prints only lines containing `apple`.
- (b) – `sed` prints only those lines that match the pattern 'apple' by suppressing default output using `-n` and explicitly printing matched lines using the `p` command.
- (c) – `awk` does the pattern matching and prints full lines that contain the word `apple`.
- (d) – prints only the first field, if the line (`$0`) contains the word `apple`, not the entire line.
- (e) – replaces the first occurrence `apple` with `fruit` in each matching line using the `s` substitute command and prints all the lines.

---

## Question 9 (grep) [MSQ] [8]

Anish wanted to extract phone numbers from the following data. He knows that `grep -oE` can print the pattern selectively using extended regular expression. Please help him choose the correct regular expression to achieve that.

**Sample Input**

```text
name,phone,email,region
Madan,1-158-662-4996,madan-raja@outlook.ca,GA
Persaud,1-877-704-5869,persaud@google.edu,Meghalaya
Srivas,1-516-922-8416,k-srivas@icloud.com,HR
Swami,761-1395,swami@google.couk,Haryana
Subram,981-5610,subram3142@yahoo.org,Karnataka
Nirmal,474-7526,nirmal@icloud.org,Madhya Pradesh
Sahni,151-8534,sahni@hotmail.ca,KA
Mahajan,1-548-689-8736,mahajan@icloud.couk,Bihar
Rana,1-528-385-7783,rana4716@yahoo.org,AN
```

**Sample Output**

```text
1-158-662-4996
1-877-704-5869
1-516-922-8416
761-1395
981-5610
474-7526
151-8534
1-548-689-8736
1-528-385-7783
```

Options:

(a)

```bash
[0-9]{1}\-[0-9]{3}\-[0-9]{3}\-[0-9]{4}|[0-9]{3}\-[0-9]{4}
```

(b)

```bash
[0-9]{1}-[0-9]{3}-[0-9]{3}-[0-9]{4}|[0-9]{3}-[0-9]{4}
```

(c)

```bash
\b[0-9]-[0-9]{3}-[0-9]{3}-[0-9]{4}\b
```

(d)

```bash
\b[0-9].*[0-9]{3}-[0-9]{4}\b|[0-9]{3}-[0-9]{4}\b
```

(e)

```text
None of these
```

### Answer

(a), (b), (d)

### Explanation

- (a) – Uses alternation (`|`) to match either of the two phone number formats:
  - `[0-9]{1}\-[0-9]{3}\-[0-9]{3}\-[0-9]{4}` matches the 11-digit format `X-XXX-XXX-XXXX`.
  - `[0-9]{3}\-[0-9]{4}` matches the 7-digit format `XXX-XXXX`. Hence, it matches both formats. 
- (b) – Uses the same two patterns as option (a), separated by the alternation (`|`) operator. 
- (c) – Uses `\b` word boundaries and matches only `X-XXX-XXX-XXXX`, but it misses the 7-digit format.
- (d) – The regex `.*` matches zero or more characters. 
  - `[0-9].*[0-9]{3}-[0-9]{4}` matches a single digit followed by any combination of characters, then 3 digits, a hyphen (-), and 4 digits.
  - `[0-9]{3}-[0-9]{4}` matches 3 digits, a hyphen (-), and 4 digits. The two patterns are separated by `|`. 

**Note:** 

The regex `.*` works for this sample file, but it is greedy and could overmatch in other cases. As `.*` can match zero or more occurrences of any character except newline character by default.

---

## Question 10 (find) [MSQ] [8]

You need to replicate the following `find` command using a bash script without using the find command:

```bash
find /opt/se2001/ -type f -name "*.md" -mindepth 1 -maxdepth 1
```

Which of the following bash scripts correctly replicates the functionality of the find command? (Select all that apply):

***Note:***

- `-f` unary operator tests for file
- `-x` unary operator checks for executable
- `-d` unary operator checks for directory

(a)

```bash
#!/bin/bash

for file in /opt/se2001/*.md; do
    if [[ -f "$file" ]]; then
        echo "$file"
    fi
done
```

(b)

```bash
#!/bin/bash

for file in $(ls /opt/se2001/*.md); do
    if [[ -f "$file" ]]; then
        echo "$file"
    fi
done
```

(c)

```bash
#!/bin/bash

for dir in /opt/se2001/*; do
    if [[ -d "$dir" && "$dir" == *.md ]]; then
        echo "$dir"
    fi
done
```

(d)

```bash
#!/bin/bash

for file in /opt/se2001/*; do
    if [[ "$file" == *.md ]]; then
        echo "$file"
    fi
done
```

### Answer

(a), (b)

### Explanation

`find` command searches for files with the extension `.md` in the `/opt/se2001` directory.

`mindepth 1` & `maxdepth 1` indicate the files should be located in `/opt/se2001` directory only, and it does not include any subdirectories.  

- (a) - The glob `/opt/se2001/*.md` searches for entries that match the pattern and the condition check using `-f` ensures only files are printed. 
- (b) - Uses command substitution `$(ls /opt/se2001/*.md)` to search for the files and uses the same condition check as the first option.
- (c) - The `-d` condition checks for directories, but find searches for files, not directories.
- (d) The condition check `[[ "$file" == *.md ]]` will match files and directories with `.md`. Hence, incorrect as directories should not be matched.

---

## Question 11 (sed, awk) [MSQ] [8]

From the following option select the correct command which will remove all the HTML tags. A sample HTML file is provided for your reference.

**Sample Input**
```text
A <b>table</b> is an arrangement of <a href="/wiki/Information" title="Information">information</a> or <a href="/wiki/Data" title="Data">data</a>,
```

**Sample Output**
```text
A table is an arrangement of information or data,
```

(a)

```bash
sed 's/<[^>]*>//g' file.html
```

(b)

```bash
sed 's/<[^>].*//g' file.html
```

(c)

```bash
awk '{gsub(/<[^>]*>/, ""); print}' file.html
```

(d)

```bash
awk '{gsub(/<[^>].*>/, ""); print}' file.html
```

### Answer

(a), (c)

### Explanation

`gsub` stands for global substitution. It searches for all matches of a regex and replaces them with the specified replacement string.

`[^>]` - The caret symbol inside the square brackets means "not". So, it means match any character that is not `>` (angular bracket). 

 - (a) - The regex `<[^>]*>` correctly matches any substring starting with `<`, followed zero or more characters except `>`, and ending with `>`. Then, the `s` command substitutes the matched pattern with an empty string globally. So, it is the correct option.
 - (b) - Incorrect because `<[^>].*` greedily matches the first `<` to the end of the line, along with any text between tags. So, it removes everything from the first `<` to the end of the line, leaving only `A` followed by a space.
 - (c) - Uses the same logic as (a), but implemented in `awk`. It finds and removes all HTML tags with `gsub`. So, it is the correct option.
 - (d) - Incorrect for the same reason as option (b) — the regex over-matches entire chunks instead of individual HTML tags and prints `A ,`.

---

## Question 12 (awk) [MSQ] [8]

In a school, two different tests were conducted on two separate days. The files `day1.csv` and `day2.csv` contain the data of student IDs and their scores for each day. Select the AWK script that will identify and print the student IDs of those who appeared for the test on both days. The files `day1.csv` and `day2.csv` will be passed as arguments respectively. Refer to the provided sample below.

**Input:**

day1.csv:

```text
student_id,score
101,85
102,78
103,92
104,88
105,76
106,90
```

day2.csv:

```text
student_id,score
101,80
103,89
105,91
107,83
108,75
```

**Expected Output**

```text
student_id
101
103
105
```

Which of the following AWK scripts will correctly produce the expected output? (Select all that apply):

(a)

```awk
BEGIN {FS=","}
FNR == NR { students[$1]=$1; next }
students[$1] {print students[$1]}
```

(b)

```awk
BEGIN {FS=","}
FNR != NR { students[$1]=$1; next }
students[$1] {print students[$1]}
```

(c)

```awk
BEGIN {FS=","}
FNR == NR { students[$1]=$1; next }
students[$1] {print}
```

(d)

```awk
BEGIN {FS=","}
FNR == NR { students[$1]++; next }
students[$1] {print $1}
```

### Answer

(a), (d)

### Explanation

Syntax -
- `FNR` stands for file record number. `NR` is the total number of records across both files. So, for each file, `FNR` resets to 1 when it reads a new file but `NR` will continue incrementing the count across the files.   
- `FNR == NR` – Checks whether the current record (line) belongs to the first input file.
- `students[$1]=$1` – Stores the first field (student ID) as both the array index and value in the students' associative array.
- `students[$1]++` – Increments the count of the student ID (`$1`) in the students' associative array.
- `next` – Skips the remaining AWK statements and moves to the next input record.

Options -

- (a) – Stores student IDs from the first file into an array. While reading the second file, it checks if the ID exists in the array using `students[$1]` and prints it. So, it is the correct option.
- (b) - Stores IDs from the second file instead of the first. Since the first file is processed before the second file, the array is empty while processing the first file, so the logic fails.
- (c) – Correctly identifies common IDs, but prints the entire line from the second file (ID + score) rather than the student ID only, so it doesn’t match the required output. 
- (d) – Stores each ID from the first file and then, while reading the second file, prints only the ID, if it was already seen. This matches the expected output.

---

## Question 13 (grep) [MSQ] [8]

Which of the following commands can be used to extract only the package name and its architecture from the log file, as shown in the desired output? (Select all that apply)

**Sample Log file:**

```text
2023-12-09 status installed nginx-core:amd64 1.18.0-6ubuntu14.4
2023-12-09 configure libnginx-mod-http-lua:amd64 1.18.0-6ubuntu14.4
2023-12-09 status unpacked libnginx-mod-http-lua:amd64 1.18.0-6ubuntu14.4
2023-12-09 status half-configured libnginx-mod-http-lua:amd64 1.18.0-6ubuntu14.4
```

**Desired Output**

```text
nginx-core:amd64
libnginx-mod-http-lua:amd64
libnginx-mod-http-lua:amd64
libnginx-mod-http-lua:amd64
```

(a)

```bash
grep -oE '[[:alnum:]-]+:[[:alnum:]]+' log.txt
```

(b)

```bash
grep -oE '[[:alnum:]]+:[[:alnum:]]+' log.txt
```

(c)

```bash
grep -o '[a-zA-Z0-9]*:[a-zA-Z0-9]*' log.txt
```

(d)

```bash
grep -o '[a-zA-Z0-9-]*:[a-zA-Z0-9]*' log.txt
```

### Answer

(a), (d)

### Explanation

- (a) - `[[:alnum:]-]+` matches one or more consecutive occurrences of alphabets, digits, and hyphen. `:[[:alnum:]]+` correctly matches architecture names like `amd64`
- (b) - does not allow hyphen in package names, so it fails for names like `libnginx-mod-http-lua` leading to incomplete package names
- (c) - only matches zero or more occurrences of letters/numbers, but misses hyphen again leading to incomplete package names
- (d) - matches zero or more occurrences of alphabets, numbers and hyphen in the package name, and `[a-zA-Z0-9]*` matches architecture names containing only letters and digits. So, it is the correct option

---

## Question 14 (bash) [NAT] [8]

Consider the following bash script:

```bash
#!/usr/bin/bash

(sleep 5; echo "Task 1 done") &
(sleep 10; echo "Task 2 done") &
(sleep 3; echo "Task 3 done") &
wait # Wait until all background processes complete
echo "All tasks completed"
```

How many seconds will it take before the string "All tasks completed" is printed?

### Answer

10

### Explanation

All three tasks run in separate subshells (`()`) in the background due to the `&` operator. The `wait` command pauses the script until all background jobs are completed. So, the task with the longest duration determines when `wait` will finish.

---

## Question 15 (bash) [NAT] [8]

Consider the following command:

```bash
find /home/user/docs -type f -name "*.txt" -mtime -5 | wc -l
```

Given the following output from `ls -l` in the /home/user/docs directory:

```bash
$ date
Fri Aug 16 10:00:00 IST 2024
$ ls -l
-rw-r--r-- 1 user group 512 Aug 11 08:30 report.txt
-rw-r--r-- 1 user group 1024 Aug 12 10:00 summary.txt
-rw-r--r-- 1 user group 2048 Aug 13 11:15 notes.txt
-rw-r--r-- 1 user group 4096 Aug 14 14:45 plan.txt
-rw-r--r-- 1 user group 2048 Aug 10 09:50 outline.txt
-rw-r--r-- 1 user group 1024 Aug 15 12:20 draft.txt
-rw-r--r-- 1 user group 4096 Aug 16 09:00 final.txt
```

How many `.txt` files will the find command count?

**Hint:**

```bash
-type c
File is of type c

    b block (buffered) special

    c character (unbuffered) special

    d directory

    p named pipe (FIFO)

    f regular file

-mtime n
    File's data was last modified n*24 hours ago. See the comments for -atime to understand how rounding affects the interpretation of file modification times.
```

### Answer

5

### Explanation

- `-type f` - Selects regular files.
- `-name "*.txt"` - Selects files (in this case) ending in `.txt`. 
- `-mtime -5` - Selects files modified less than 5 * 24 hours ago.

The command searches for regular `.txt` files in `/home/user/docs` modified within the last 120 hours (5 x 24 hours). From `ls -l` output, the files `summary.txt`, `notes.txt`, `plan.txt`, `draft.txt`, and `final.txt` qualify, so the count is 5.