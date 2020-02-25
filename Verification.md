# Verification
This page provides the usage information for the verification which can be used in the YAML test code's key. ["exec"](https://github.com/lifull-dev/bucky-core/wiki/Bucky-Test-Code-Reference#exec-configuration-reference)
.
## Verification List
* [assert_title](#assert_title)
* [assert_text](#assert_text)
* [assert_contained_text](#assert_contained_text)
* [assert_contained_url](#assert_contained_url)
* [assert_contained_attribute](#assert_contained_attribute)
* [assert_is_number](#assert_is_number)
* [assert_display](#assert_display)
* [assert_exist_part](#assert_exist_part)
* [assert_not_exist_part](#assert_not_exist_part)


## assert_title
Assert the title of page is the same as the value of expect.

```YAML
exec:
  verify: assert_title
  expect: "Some title"
```

## assert_text
Assert the text of the element is the same as the value of expect.

```YAML
exec:
  verify: assert_text
  page: page_name
  part: part_name
  expect: "text in the element"
```

## assert_contained_text
Assert the value of expect is contained in the text of the element.

```YAML
exec:
  verify: assert_contained_text
  page: page_name
  part: part_name
  expect: "text was contained in the element"
```

## assert_contained_url
Assert the value of expect is contained in the url of current page.

```YAML
exec:
  verify: assert_contained_text
  expect: "text was contained in url"
```

## assert_contained_attribute
Assert the element has the same attribute as the value of expect.

```YAML
exec:
  verify: assert_contained_attribute
  page: page_name
  part: part_name
  expect: "attribute name"
```

## assert_is_number
Assert the text of the element is a number.

```YAML
exec:
  verify: assert_is_number
  page: page_name
  part: part_name
```

## assert_display
Assert that the element displays in the current page.

```YAML
exec:
  verify: assert_display
  page: page_name
  part: part_name
```

## assert_exist_part
Assert that the element exists in the current page.

```YAML
exec:
  verify: assert_exist_part
  page: page_name
  part: part_name
```

## assert_not_exist_part
Assert that the element doesn't exist in the current page.

```YAML
exec:
  verify: assert_not_exist_part
  page: page_name
  part: part_name
```
