# Bucky Command
## Command List
* new
* make page
* line
* run
* rerun

## new
Create a new directory, includes the config files that Bucky needs.
```bash
Usage: new PROJECT_NAME
```

## make service
Create a new service directory
```bash
Usage: make service SERVICE_NAME
```

## make page
Create a new directory, includes some config files that Bucky needs.
```bash
Usage: make page [-s] [-d] 
```

## run
```bash
# Condition filter using option
Usage: run [options]

Options:
    -d, --debug # Won't insert test result into DB
    -t, --test_category TEST_CATEGORY
    -s, --suite_name SUITE_NAME
    -S, --service SERVICE
    -c, --case CASE_NAME
    -D, --device DEVICE
    -p, --priority PRIORITY
    -r, --re_test_count RE_TEST_COUNT # How many round you run tests
    -l, --label LABEL_NAME
    -m, --link_check_max_times MAX_TIMES # Works only with which category is linkstatus
```

## rerun
```bash
Usage: rerun [options]

Options:
    -d, --debug # Won't insert test result into DB
    -r, --re_test_count RE_TEST_COUNT # How many round you run tests
    -j, --job_id JOB_ID
```
