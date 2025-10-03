# Linux
Collection of random brain dumps

### Bash
#### List files that contain 3 characters 
```bash
grep -l -E '.{3}' *
```

#### Read into array
``` bash
readarray -t files < <(ls -1)
```

#### Convert array into json
``` bash
for file in "${files[@]}"; do
  echo "$file"
done
```


#### Trap exit code in script
``` bash
man bash # There is no man for trap
trap 


### Awk
#### Match names between Host_ and .yml
```awk
 ls -1 | awk 'match($0, /^Host_(LLDS_|SN-)(.*)\.yml$/, arr) { print arr[1]arr[2] }'
 ```

### General commands
#### patching
``` bash
diff -u original changed > patch
patch original < patch
```

