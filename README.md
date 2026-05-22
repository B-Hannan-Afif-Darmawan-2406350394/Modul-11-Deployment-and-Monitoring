# REFLECTION 1
1. Compare the application logs before and after you exposed it as a Service. Try to open the app several times while the proxy into the Service is running. What do you see in the logs? Does the number of logs increase each time you open the app?

- Yang terlihat di logs adalah HTTP request (GET). Ya, karena dia akan mencatat HTTP request yang terjadi pada aplikasi. 

2. Notice that there are two versions of `kubectl get` invocation during this tutorial section. The first does not have any option, while the latter has `-n` option with value set to `kube-system`. What is the purpose of the `-n` option and why did the output not list the pods/services that you explicitly created?

- -n adalah singkatan dari namespace. Namespace dalam kubernetes berfungsi sebagai "ruang kerja" di dalam satu cluster fisik yang sama. Fitur ini digunakan untuk mengelompokkan dan mengisolasi sumber daya. Opsi -n digunakan untuk memberi tahu perintah kubectl agar melakukan pencarian atau menjalankan instruksi hanya di dalam namespace spesifik yang disebutkan setelah opsi tersebut. Dalam contoh ini, namespace = `kube-system`.

- Karena dengan menambahkan `-n kube-system`. Kubernetes hanya fokus ke dalam namespace `kube-system`.





