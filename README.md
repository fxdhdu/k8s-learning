# guestbook

搭建一个标准的 Operator 项目脚手架
`kubebuilder init --domain fxdhdu.github.io --repo github.com/fxdhdu/guestbook`

为名为 Guestbook 的 CR 搭建代码骨架。
生成 API 类型（Schema）和控制器（Controller）框架
`kubebuilder create api --group webapp --version v1 --kind Guestbook`

生成 DeepCopy `api/v1alpha1/zz_generated.deepcopy.go`
为 api/v1/ 中定义的所有类型自动实现 DeepCopyObject 方法。
`make generate`

生成 CRD/RBAC
`make manifests`

Install the CRDs into the cluster
`make install`   
`kubectl get crd guestbooks.webapp.fxdhdu.github.io`

To delete your CRDs from the cluster
`make uninstall`  
`kubectl delete crd guestbooks.webapp.fxdhdu.github.io`

run your controller
`make run`        

Install instances of custom resources
`kubectl apply -k config/samples/`

You can have a look at your applied resource now:
`kubectl get guestbooks.webapp.fxdhdu.github.io guestbook-sample -o yaml`

`kubectl delete guestbooks.webapp.fxdhdu.github.io guestbook-sample`

# memcached-operator

kubebuilder init --domain fxdhdu.github.io --repo github.com/fxdhdu/memcached-operator
kubebuilder create api --group cache --version v1alpha1 --kind Memcached
kubectl apply -f config/sample/cache_v1alpha1_memcached.yaml

