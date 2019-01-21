# to find login patterns.

for i in $(find directory/logs/ -iname "search-directory")
do
grep -i "search-pattern" $i|awk -F' ' '{print $(NF-1),$4}' >> /tmp/output.txt
done

sed -i 's/\[/ /g' output.txt
