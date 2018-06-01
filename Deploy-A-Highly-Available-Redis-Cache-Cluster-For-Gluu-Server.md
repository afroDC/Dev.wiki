# Highly Available Redis Cache Cluster For Gluu Server

This is a relatively easy way to get a functioning Redis-cluster for use as cache in Gluu Server. The lessons here can be used for any other utility that uses Redis for caching as long as the client has a library that can utilize the Redis-cluster protocol. See https://redis.io/clients.

Prerequisites:

- Gluu Server Standalone or Cluster environment installed
- Redis-server installed on each node you want to deploy Redis-clusters on

## Configure and Deploy Redis Cluster

Create a.conf, b.conf and c.conf on all the nodes you want the redis-cluster to be on:

a.conf
```
protected-mode no
port 6379
pidfile /var/run/redis_6379.pid
cluster-enabled yes
cluster-config-file nodes-6379.conf
cluster-node-timeout 2000
cluster-slave-validity-factor 0
save ""
appendonly no
auto-aof-rewrite-percentage 0
tcp-backlog 511
loglevel notice
logfile /var/log/redis_6379.log
```
b.conf
```
protected-mode no
port 6380
pidfile /var/run/redis_6380.pid
cluster-enabled yes
cluster-config-file nodes-6380.conf
cluster-node-timeout 2000
cluster-slave-validity-factor 0
save ""
appendonly no
auto-aof-rewrite-percentage 0
tcp-backlog 511
loglevel notice
logfile /var/log/redis_6380.log
```
c.conf
```
protected-mode no
port 6381
pidfile /var/run/redis_6381.pid
cluster-enabled yes
cluster-config-file nodes-6381.conf
cluster-node-timeout 2000
cluster-slave-validity-factor 0
save ""
appendonly no
auto-aof-rewrite-percentage 0
tcp-backlog 511
loglevel notice
logfile /var/log/redis_6381.log
```

- Ideally you should have 3 or more redis-cluster nodes. In the event of failure there needs to be at least 2 active masters to adjudicate in a quorum to upgrade a slave to master.

- Launch a.conf, b.conf and c.conf on both nodes:

```
redis-server /path/to/a.conf & redis-server /path/to/b.conf & redis-server /path/to/c.conf
```

They should be broadcasting on ports 6379, 16379, 6380, 16380, 6381, 16381 on all servers. Note that the 163* ports are used for Redis to Redis communication.

Next install Ruby and Gem for the redis-cluster Ruby Script.

```
gem install redis
```

After that locate `redis-trib.rb`:

```
/path/to/redis-trib.rb create --replicas 2 ${NODE_1}:6379 ${NODE_1}:6380 ${NODE_1}:6381 \
${NODE_2}:6380 ${NODE_2}:6379 ${NODE_2}:6381 
```

This will prompt you if you want to configure the server in a certain way. Write `yes`.

Note there's also a python redis cluster script https://github.com/Grokzen/redis-py-cluster. I haven't tested it yet though. I imagine it will be easier to use than Ruby considering the dependencies and pain in the ass that Ruby, RVM and gem add to the equation.

## Configure Gluu Server

In either the oxTrust/Identity GUI (/identity/configuration/update) or LDAP directly:

cacheProviderType should be REDIS

in `redisConfiguration`:

- Change `redisProviderType` to `CLUSTER`

- Add this to `oxCacheConfig` for Redis servers.

```
${NODE_1}:6379,${NODE_1}:6380,${NODE_1}:6381,${NODE_2}:6379,${NODE_2}:6380,${NODE_2}:6381
```

Where ${NODE_N} refers to the servers you have Redis-clusters deployed on.

- Set config to CLUSTER instead of STANDALONE.