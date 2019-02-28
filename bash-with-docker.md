```bash
#!/usr/bin/env bash                                                                                                                               
dockerimg="test"                                                                                                                                  
app="$1"                                                                                                                                          
shift                                                                                                                                             
args=("$@")                                                                                                                                       
docker run --user $(id -u):$(id -g) "$dockerimg" python /tmp/$app.py "$@"                    
```

## execute like this
```bash
./run.sh simple_tool --description "foo fee fi fum" --something "something else"
```

### Dockerfile
```Dockerfile
FROM centos:7
COPY simple_tool.py /tmp/
```

### Python code
```python
import argparse

def main():
    parser = argparse.ArgumentParser(description='Simple Program')
    parser.add_argument("--description",help="description",required=True)
    parser.add_argument("--something",help="something")
    args=parser.parse_args()

    print "description->",args.description
    print "something->",args.something


if __name__=="__main__":
    main()
```