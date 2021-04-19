# User operation
This page provides the usage information for the user operation which can be used in the YAML test code's key. ["exec"](https://github.com/lifull-dev/bucky-core/wiki/Bucky-Test-Code-Reference#exec-configuration-reference)
.
## User operation List
* [go](#go)
* [back](#back)
* [refresh](#refresh)
* [input](#input)
* [clear](#clear)
* [click](#click)
* [choose](#choose)
* [accept_alert](#accept_alert)
* [switch_to_next_window](#switch_to_next_window)
* [switch_to_previous_window](#switch_to_previous_window)
* [switch_to_newest_window](#switch_to_newest_window)
* [switch_to_oldest_window](#switch_to_oldest_window)
* [switch_to_the_window](#switch_to_the_window)
* [close](#close)
* [wait](#wait)
* [stop](#stop)

## go
Access the url.
```YAML
exec:
  operate: go
  url: https://github.com/
```

## back
Go back the last page.
```YAML
exec:
  operate: back
```

## refresh
Refresh the page.
```YAML
exec:
  operate: refresh
```

## input
Input the text.

Use page and part to specific the input element.
```YAML
exec:
  operate: input
  page: page_name
  part: part_name
  word: Write something
```

## clear
Clear the text.

Use page and part to specific the input element.
```YAML
exec:
  operate: clear
  page: page_name
  part: part_name
```

## click
Click the element.

Use page and part to specific the element.
> Note: The element should be clickable, or it will get an error.
```YAML
exec:
  operate: click
  page: page_name
  part: part_name
```

> Note: Use num and locate to choose in multiple elements.
```YAML
exec:
  operate: click
  page: page_name
  part: 
    num: 0 # The number start from 0
    locate: part_name
```


## choose
Choose the option in select element.

Use page and part to specific the select element.
> Note: The option can be chosen by three ways: index, value or text.

By index:
> Note: Index is start by 0.
```YAML
exec:
  operate: choose
  page: page_name
  part: part_name
  index: 0
```
By value:
```YAML
exec:
  operate: choose
  page: page_name
  part: part_name
  value: value in tag
```
By text:
```YAML
exec:
  operate: choose
  page: page_name
  part: part_name
  text: option text
```

## accept_alert
Accept the alert in page.

```YAML
exec:
  operate: accept_alert
```

## switch_to_next_window
Switch to the next tab in browser.

```YAML
exec:
  operate: switch_to_next_window
```

## switch_to_previous_window
Switch to the previous tab in browser.

```YAML
exec:
  operate: switch_to_previous_window
```

## switch_to_newest_window
Switch to the newest tab in browser.

```YAML
exec:
  operate: switch_to_newest_window
```

## switch_to_oldest_window
Switch to the oldest tab in browser.

```YAML
exec:
  operate: switch_to_oldest_window
```

## switch_to_the_window
Switch to specific tab by name.

```YAML
exec:
  operate: switch_to_the_window
  window_name: tab name
```

## close
Close the current tab in browser.

```YAML
exec:
  operate: close
```

## wait
Add some wait times in the test.

> Note: Wait times can only be set in second.

```YAML
exec:
  operate: wait
  sec: 5
```

## stop
Add stop point in the test.

> Note: Continue triggers by enter key.

```YAML
exec:
  operate: stop
```