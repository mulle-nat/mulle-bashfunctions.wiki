## Figure out if the script is sourced or executed

Assuming your script is called "config.sh":

``` bash
if [ "${MULLE_EXECUTABLE##*/}" = "config.sh" ]
then
   printf "executed\n"
fi
```

## Dump all values set by mulle-bashfunctions:

``` bash
#! /usr/bin/env mulle-bash

all_vars()
{
   (set -o posix ; set | sort)
}

all_envs=`printenv`

.foreachline variable in `all_vars`
.do
    key="${variable%%=*}"
    r_escaped_grep_pattern "${key}"
    if grep -E -q "^${RVAL}=" <<< "${all_envs}"
    then
       .continue
    fi    
    case "${key}" in 
       C_*|MULLE_*)
          printf "%s\n" "${variable}"
       ;;
    esac
.done
```

