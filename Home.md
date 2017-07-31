#!/bin/bash

HOSTNAME=$(hostname)
logpath=/var/log/${HOSTNAME}
mydir=./tmpabc
today=$(date | awk "{print \$3}")
year=$(date | awk "{print \$6}")
moon=$(date | awk "{print \$2}")

if [ "${moon}" = "Jan" ]; then
moon=01
fi
if [ "${moon}" = "Feb" ]; then
moon=02
fi
if [ "${moon}" = "Mar" ]; then
moon=03
fi
if [ "${moon}" = "Apr" ]; then
moon=04
fi
if [ "${moon}" = "May" ]; then
moon=05
fi
if [ "${moon}" = "Jun" ]; then
moon=06
fi
if [ "${moon}" = "Jul" ]; then
moon=07
fi
if [ "${moon}" = "Aug" ]; then
moon=08
fi
if [ "${moon}" = "Sep" ]; then
moon=09
fi
if [ "${moon}" = "Oct" ]; then
moon=10
fi
if [ "${moon}" = "Nov" ]; then
moon=11
fi
if [ "${moon}" = "Dec" ]; then
moon=12
fi
usage(){
echo "USAGE: ./getlog logname [start_moon start_day start_hour end_moon end_day end_hour]"
echo "Default Period: ${moon}${today}d 00h ${moon}${today}d 23h"
exit 1
}

catlog(){
tmpdir=$1
tarlist=$(ls ${tmpdir} | grep tar.gz | sort)
for tmpfile in ${tarlist}
do
mkdir ${mydir}
echo "tar file ${tmpdir}/${tmpfile}"
tar -zxvf ${tmpdir}/${tmpfile} -C ${mydir} > /dev/null 2>&1
tmpfile=$(find ${mydir} -name "${logname}*" | xargs ls -lrt | awk '{print $9}')
if [ -n "${tmpfile}" ]; then
echo -e "\033[32m${tmpfile}\033[0m"
cat ${tmpfile} >> ./${logname}
else
echo -e "\033[31mget $logname log fail\033[0m"
fi
rm -rf ${mydir} > /dev/null 2>&1
echo "-----------------------------------------------------"
done

}

if [ $# -eq 7 ] || [ $# -eq 1 ]; then
logname=$1
motmp=`printf "%02d" ${2:-${moon}}`
daytmp=`printf "%02d" ${3:-${today}}`
bgday=${year}${motmp}${daytmp}
bghour=${4:-0}
motmp=`printf "%02d" ${5:-${moon}}`
daytmp=`printf "%02d" ${6:-${today}}`
edday=${year}${motmp}${daytmp}
edhour=${7:-23}
else
usage
fi

if [ $bgday -eq $edday ] && [ $bghour -gt $edhour ]; then
echo "Begin-hour cannot greater than End-hour"
exit 0
fi

if [ $bgday -le $edday ]; then
daylist=$(ls $logpath | awk "{if ( \$1 >= $bgday && \$1 <= $edday) print \$1}" | sort -n)
else
tmplist1=$(ls $logpath | awk "{if ( \$1 >= $bgday) print \$1}" | sort -n)
tmplist2=$(ls $logpath | awk "{if ( \$1 <= $edday) print \$1}" | sort -n)
daylist=$(echo $tmplist1 $tmplist2)
fi

for tmp in $daylist
do
echo "************************ DAY $tmp ************************"

if [ "${tmp}" = "${bgday}" ] && [ "${tmp}" = "${edday}" ]; then #only one day
hourlist=$(ls ${logpath}/${tmp} | awk "{if ( \$1 >= $bghour && \$1 <= $edhour) print \$1}" | sort -n)
elif [ "${tmp}" = "${bgday}" ]; then
hourlist=$(ls ${logpath}/${tmp} | awk "{if ( \$1 >= $bghour) print \$1}" | sort -n)
elif [ "${tmp}" = "${edday}" ]; then
hourlist=$(ls ${logpath}/${tmp} | awk "{if ( \$1 <= $edhour) print \$1}" | sort -n)
else
hourlist=$(ls ${logpath}/${tmp} | awk "{print \$1}" | sort -n)
fi

for tmphr in ${hourlist}
do
catlog ${logpath}/${tmp}/${tmphr}
done
echo ""
done
