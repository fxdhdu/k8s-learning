kubebuilder init --domain fxdhdu.github.io --repo github.com/fxdhdu/guestbook
kubebuilder create api --group webapp --version v1 --kind Guestbook

make generate   # 生成 DeepCopy
make manifests  # 生成 CRD/RBAC

make install    # Install the CRDs into the cluster
make uninstall  # To delete your CRDs from the cluster
make run        # run your controller

kubectl get crd guestbooks.webapp.fxdhdu.github.io
kubectl delete crd guestbooks.webapp.fxdhdu.github.io

kubectl apply -k config/samples/
kubectl get guestbooks.webapp.fxdhdu.github.io guestbook-sample -o yaml
kubectl delete guestbooks.webapp.fxdhdu.github.io guestbook-sample


kubebuilder init --domain fxdhdu.github.io --repo github.com/fxdhdu/memcached-operator
kubebuilder create api --group cache --version v1alpha1 --kind Memcached

