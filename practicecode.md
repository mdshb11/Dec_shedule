# kubernetes deployment file
apiVersion: v1/apps
kind: Deployements
metadata: 
  name: shb-app
spec:
  replica: 5
  template:
    lables:
      matchlables:
        name: shb-app
  containers:
    name: shb-app
    image: shb-app/latast
    containerPort:
      ports: 
        80:80
    
