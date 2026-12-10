
```
curl -u fb-write \
  -H "Content-Type: application/n-quads" \
  -H "Content-Encoding: gzip" \
  --data-binary @statements.nq.gz \
  "https://open-gdb.lod4hss.org/repositories/sem-tei/statements?context=%3Chttps://sem-tei.lod4hss.org/graph/data%3E"
```

```
curl -u fb-write \
  -H "Content-Type: application/n-quads" \
  --data-binary @dump.nq \
  "https://open-gdb.lod4hss.org/repositories/sem-tei/statements?context=%3Chttps://sem-tei.lod4hss.org/graph/data%3E"
```



## Create shacl

```
read -s -p "Password: " PASS
echo

curl -v --fail-with-body \
  -u "fb-write:$PASS" \
  -X POST \
  -H "Content-Type: application/sparql-update" \
  --data-binary @shacl-create.rq \
  "https://open-gdb.lod4hss.org/repositories/sem-tei/statements"
```




## ONe file after the other, to slow

```
read -s -p "Password: " PASS
echo

find . -name "*.ttl" -type f | while read -r file; do
  echo "Uploading: $file"
  curl -f -u "fb-write:$PASS" \
    -H "Content-Type: text/turtle" \
    --data-binary @"$file" \
    "https://open-gdb.lod4hss.org/repositories/sem-tei/statements?context=<https://sem-tei.lod4hss.org/graph/data>" \
    || echo "FAILED: $file" >&2
done
```







## Upload to localhost

N.B. Excaped < > in URI
   
```
find . -name "*.ttl" -type f | while read -r file; do
echo "Uploading: $file"
curl -f  \
    -H "Content-Type: text/turtle" \
    --data-binary @"$file" \
    "http://localhost:9090/rdf4j-server/repositories/sem-tei/statements?context=%3Chttps://sem-tei.lod4hss.org/graph/data%3E" \
    || echo "FAILED: $file" >&2
done
```


## Dump

```
curl -X GET \
  -H "Accept: application/n-quads" \
  "http://localhost:9090/rdf4j-server/repositories/sem-tei/statements" \
  -o dump.nq
```







