Volumes 
Use case 
-	Mount	data	at	container	startup
-	Persist	data	when	a	container	is	deleted
-	Share	data	between	containers
-	Speed	up	I/O	by	circumventing	the	union	filesystem
Type of volumes 
•	A host volume lives on the Docker host's filesystem and can be accessed from within the container. To create a host volume:
•	docker run -v /path/on/host:/path/in/container ...
•	An anonymous volume is useful for when you would rather have Docker handle where the files are stored. It can be difficult, however, to refer to the same volume over time when it is an anonymous volumes. To create an anonymous volume:
•	docker run -v /path/in/container ...
•	A named volume is similar to an anonymous volume. Docker manages where on disk the volume is created, but you give it a volume name. To create a named volume:
•	docker volume create somevolumename
docker run -v name:/path/in/container ...
Commands
-	docker volume create <volume name>
-	docker volume inspect <volume name>
-	passing the volume to a container
o	docker container run -it -v <volume name>:/<the point at which mount the volume> centos:7 bash
mount is similar command -mount: Consists of multiple key-value pairs, separated by commas and each consisting of a <key>=<value> tuple. The --mount syntax is more verbose than -v or --volume, but the order of the keys is not significant, and the value of the flag is easier to understand.
•	The type of the mount, which can be bind, volume, or tmpfs. This topic discusses bind mounts, so the type is always bind.
•	The source of the mount. For bind mounts, this is the path to the file or directory on the Docker daemon host. May be specified as source or src.
•	The destination takes as its value the path where the file or directory is mounted in the container. May be specified as destination, dst, or target.
•	The readonly option, if present, causes the bind mount to be mounted into the container as read-only.
•	The bind-propagation option, if present, changes the bind propagation. May be one of rprivate, private, rshared, shared, rslave, slave.
•	The consistency option, if present, may be one of consistent, delegated, or cached. This setting only applies to Docker Desktop for Mac, and is ignored on all other platforms.
•	The --mount flag does not support z or Z options for modifying selinux labels.
-	
Things to remember for volume
-	Volumes cannot be removed if they are being used by a container even it is not running
-	When the create a new docker image from docker commit it does not include the volume
-	named volumes are created under  /var/lib/docker/volumes/<name>/_data
-	In this demo, we saw two key points about volumes: they exist outside the container’s layered filesystem, meaning that not only are they not captured on image creation, they don’t participate in the usual copy on write procedure when manipulating files in the writable container layer. Second, we saw that manipulating files on the host that have been mounted into a container immediately propagates those changes to the running container; this is a popular technique for developers who containerize their running environment, and mount in their in-development code so they can edit their code using the tools on their host machine that they are familiar with, and have those changes immediately available inside a running container without having to restart or rebuild anything.
-	

Commands 
-	docker container commit <container ID> demo:snapshot . Creates a new image.

Volume in docker file 
-	#	string	example
o	 VOLUME	/myvolume 
-	#	string	example	with	multiple	volumes
o	 VOLUME	/www/website1	/www/website2
-	 #	JSON	example
o	 VOLUME	["myvol1",	"myvol2"]
Security concerns 
-	Point	of	ingress	to	the	host	and	other	containers 
-	Don't	mount	things	unnecessarily
-	Use	the	:ro	flag
-	Linux:	in-memory	tmpfs	mounts	available
Docker image storage 
-	The containers storage [non persistent ] 
o	Overlay  e.g AUFS and overlayFS , this is more common one , overlay2 new thing
o	Snapshotting : device mapper, btrfs and 

o	Linux use aufs generally and windows uses windows filter 

-	General rule of thumb overlay2 -> aufs -> devicemapper -> btrfs ,zfs (only if the backing filesystem allows this)
-	Overlay are generally better at memory efficient 
-	Block or snapshotting is better in write heavy workload better when many layer and deep filesystems
-	Docker info gives which storage driver used 
-	The devicemapper driver uses block devices dedicated to Docker and operates at the block level, rather than the file level. These devices can be extended by adding physical storage to your Docker host, and they perform better than using a filesystem at the operating system (OS) level.
-	Persistent storage 3 options
o	File System Storage : NTFS NFS example 
o	Block storage  : used mostly with databases as it allows snapshotting
o	Object storage : the application should be designed to use it that way 
-	/var/lib/docker/aufs/diff important folder where the difference are stored 
-	Every instruction in dockerfile will create a layer … but the some of layer are empty layer like EXPOSE so no layer in the diff folder 
-	docker history <image name> show all the layers 
Cleaning unused image 
-	docker image prune 
--all , -a		Remove all unused images, not just dangling ones
--filter		Provide filter values (e.g. ‘until=')
--force , -f		Do not prompt for confirmation

docker image prune -a --force --filter "until=2017-01-04T00:00:00"
docker image prune --filter="label=maintainer=john"
The docker system prune command is a shortcut that prunes images, containers, and networks. In Docker 17.06.0 and earlier, volumes are also pruned. In Docker 17.06.1 and higher, you must specify the --volumes flag for docker system prune to prune volumes.

Clean up unused image from the DTR
-	rest api and then garbage collector
-	delete the blog on file system
- https://docs.docker.com/datacenter/dtr/2.3/guides/admin/configure/garbage-collection/
eg : curl -vk -X DELETE https://my.docker.registry.com:5000/v2/mytestdockerrepo/manifests/sha256:66675d81b9bd5eafc105832b78abb91cab975bbcf028ca4bce4afe73f66914ee
You should get a 202 Accepted for a successful invocation.
Then run garbage collector
docker exec registry bin/registry garbage-collect --dry-run /etc/docker/registry/config.yml

rm -r <root>/v2/repositories/${name}/_manifests/tags/${tag}/index/sha256/${hash}rm -r <root>/v2/repositories/${name}/_manifests/revisions/sha256/${hash}

