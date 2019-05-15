Create Helm Chart

```sh
helm create xkcd-proxy-monorepo
```

values.yaml file changes:-

```yaml
image:
  repository: manishdigithinkit/xkcd-proxy-server
  tag: edge
  pullPolicy: Always

frontendImage:
  repository: manishdigithinkit/xkcd-proxy-client
  tag: edge
  pullPolicy: Always
```

deployment.yaml file changes:-

```yaml
 containers:
        - name: {{ .Chart.Name }}-backend
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          livenessProbe:
            httpGet:
              path: /
              port: 8000
          readinessProbe:
            httpGet:
              path: /
              port: 8000
        - name: {{ .Chart.Name }}-frontend
          image: "{{ .Values.frontendImage.repository }}:{{ .Values.frontendImage.tag }}"
          imagePullPolicy: {{ .Values.frontendImage.pullPolicy }}
          ports:
            - name: http
              containerPort: 8080
              protocol: TCP
          livenessProbe:
            httpGet:
              path: /
              port: http
          readinessProbe:
            httpGet:
              path: /
              port: http
```

Install helm chart on cluster
Note: Helm / Tiller is installed on given namespace 


```sh
helm install --name xkcd-proxy-monorepo --tiller-namespace <namespace> xkcd-proxy-monorepo
```

Check pods

```sh
kubectl get pods -n <namespace> -w
```

once pod is deployed

```sh
kubectl port-forward xkcd-proxy-monorepo-645fcbd76c-96hk8 8080:8080
```

Try manual upgrade

```sh
helm upgrade xkcd-proxy-monorepo --recreate-pods
```

visit http://localhost:8080 to check the deployed app
