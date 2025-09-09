# System Design Cheat Sheet

Comprehensive guide to designing scalable, high-performance distributed systems. Covers architectural patterns, scalability strategies, and engineering trade-offs for building enterprise-grade systems that handle millions of users and requests.

---

## Table of Contents
- [System Design Fundamentals](#system-design-fundamentals)
- [Scalability Patterns](#scalability-patterns)
- [Load Balancing Strategies](#load-balancing-strategies)
- [Caching Strategies](#caching-strategies)
- [Database Design & Sharding](#database-design--sharding)
- [CAP Theorem & Consistency](#cap-theorem--consistency)
- [High Availability Patterns](#high-availability-patterns)
- [Performance Optimization](#performance-optimization)
- [Real-World Case Studies](#real-world-case-studies)

---

## System Design Fundamentals

### Scalability Metrics

| Metric | Description | Target | Measurement |
|--------|-------------|---------|-------------|
| **Throughput** | Requests per second | 10K-100K+ RPS | Load testing, monitoring |
| **Latency** | Response time | p95 < 100ms, p99 < 500ms | APM tools, logs |
| **Availability** | Uptime percentage | 99.9% - 99.99% | SLA monitoring |
| **Capacity** | Max concurrent users | 1M+ concurrent | Stress testing |
| **Data Volume** | Storage requirements | TB to PB scale | Database metrics |

### System Design Process

```
1. Requirements Gathering
   ├── Functional Requirements
   ├── Non-functional Requirements (NFRs)
   ├── Scale Estimation
   └── Success Metrics

2. High-Level Architecture
   ├── Core Components
   ├── Data Flow
   ├── API Design
   └── Technology Stack

3. Detailed Design
   ├── Database Schema
   ├── Caching Strategy
   ├── Load Balancing
   └── Monitoring Plan

4. Scale & Optimize
   ├── Bottleneck Analysis
   ├── Performance Tuning
   ├── Cost Optimization
   └── Reliability Engineering
```

### Back-of-the-Envelope Calculations

**Latency Numbers Every Engineer Should Know:**
```
L1 cache reference:              0.5 ns
Branch mispredict:               5   ns
L2 cache reference:              7   ns
Mutex lock/unlock:               100 ns
Main memory reference:           100 ns
Compress 1KB with Snappy:        10,000 ns = 10 μs
Send 1KB bytes over 1 Gbps:      10,000 ns = 10 μs
Read 4KB randomly from SSD:      150,000 ns = 150 μs
Read 1MB sequentially from SSD:  1,000,000 ns = 1 ms
Round trip within same datacenter: 500,000 ns = 0.5 ms
Read 1MB sequentially from disk:  30,000,000 ns = 30 ms
Send packet US → Europe → US:     150,000,000 ns = 150 ms
```

**Capacity Planning Example:**
```
Daily Active Users (DAU): 10M
Peak users (during events): 5M concurrent
Average requests per user per day: 100
Peak QPS: (5M × 100) / (24 × 3600) × Peak Factor(3) = 17,361 QPS

Storage:
- User data: 10M users × 1KB = 10GB
- Daily logs: 17,361 QPS × 24 × 3600 × 1KB = 1.5TB/day
- Database growth: 1.5TB × 365 × 3 years = 1.6PB
```

---

## Scalability Patterns

### Horizontal vs Vertical Scaling

**Vertical Scaling (Scale Up)**:
```python
# Example: Upgrading database server
# Pros: Simple, no code changes
# Cons: Hardware limits, single point of failure

class DatabaseConfig:
    SMALL_INSTANCE = {
        "cpu_cores": 4,
        "memory_gb": 16,
        "storage_gb": 100,
        "max_connections": 200
    }
    
    LARGE_INSTANCE = {
        "cpu_cores": 32,
        "memory_gb": 128,
        "storage_gb": 1000,
        "max_connections": 1000
    }
    
    XLARGE_INSTANCE = {
        "cpu_cores": 96,
        "memory_gb": 384,
        "storage_gb": 4000,
        "max_connections": 3000
    }
```

**Horizontal Scaling (Scale Out)**:
```yaml
# Kubernetes Horizontal Pod Autoscaler
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web-app
  minReplicas: 3
  maxReplicas: 100
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  - type: Pods
    pods:
      metric:
        name: custom_requests_per_second
      target:
        type: AverageValue
        averageValue: "100"
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60
      policies:
      - type: Percent
        value: 100
        periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 10
        periodSeconds: 60
```

### Partitioning Strategies

**Functional Partitioning (Service Decomposition)**:
```python
# Microservices by business domain
class UserService:
    """Handles user registration, authentication, profile management"""
    
    def register_user(self, user_data):
        # User registration logic
        pass
    
    def authenticate(self, credentials):
        # Authentication logic
        pass
    
    def update_profile(self, user_id, profile_data):
        # Profile update logic
        pass

class OrderService:
    """Handles order processing, payment, fulfillment"""
    
    def create_order(self, user_id, items):
        # Order creation logic
        pass
    
    def process_payment(self, order_id, payment_info):
        # Payment processing logic
        pass
    
    def fulfill_order(self, order_id):
        # Order fulfillment logic
        pass

class InventoryService:
    """Handles product catalog, inventory management"""
    
    def check_availability(self, product_id, quantity):
        # Inventory check logic
        pass
    
    def reserve_items(self, items):
        # Inventory reservation logic
        pass
    
    def update_stock(self, product_id, quantity_change):
        # Stock update logic
        pass
```

**Data Partitioning (Sharding)**:
```sql
-- Horizontal Partitioning by User ID
-- Shard 1 (users 0-999999)
CREATE TABLE users_shard1 (
    id INT CHECK (id >= 0 AND id < 1000000),
    email VARCHAR(255) UNIQUE,
    name VARCHAR(255),
    created_at TIMESTAMP,
    PRIMARY KEY (id)
);

-- Shard 2 (users 1000000-1999999)  
CREATE TABLE users_shard2 (
    id INT CHECK (id >= 1000000 AND id < 2000000),
    email VARCHAR(255) UNIQUE,
    name VARCHAR(255),
    created_at TIMESTAMP,
    PRIMARY KEY (id)
);

-- Application-level sharding logic
class ShardedUserRepository:
    def __init__(self):
        self.shards = {
            0: Database("shard1_db"),
            1: Database("shard2_db"),
            2: Database("shard3_db"),
            3: Database("shard4_db")
        }
    
    def get_shard(self, user_id: int) -> Database:
        # Hash-based sharding
        shard_id = user_id % len(self.shards)
        return self.shards[shard_id]
    
    def create_user(self, user: User) -> User:
        shard = self.get_shard(user.id)
        return shard.execute(
            "INSERT INTO users (id, email, name, created_at) VALUES (?, ?, ?, ?)",
            user.id, user.email, user.name, user.created_at
        )
    
    def get_user(self, user_id: int) -> User:
        shard = self.get_shard(user_id)
        result = shard.execute("SELECT * FROM users WHERE id = ?", user_id)
        return User.from_dict(result) if result else None

# Consistent Hashing for Better Distribution
class ConsistentHashRing:
    def __init__(self, nodes, replicas=3):
        self.replicas = replicas
        self.ring = {}
        self.sorted_keys = []
        
        for node in nodes:
            self.add_node(node)
    
    def add_node(self, node):
        for i in range(self.replicas):
            key = self._hash(f"{node}:{i}")
            self.ring[key] = node
            self.sorted_keys.append(key)
        self.sorted_keys.sort()
    
    def remove_node(self, node):
        for i in range(self.replicas):
            key = self._hash(f"{node}:{i}")
            if key in self.ring:
                del self.ring[key]
                self.sorted_keys.remove(key)
    
    def get_node(self, key):
        if not self.ring:
            return None
        
        hash_key = self._hash(key)
        
        # Find the first node clockwise
        for ring_key in self.sorted_keys:
            if hash_key <= ring_key:
                return self.ring[ring_key]
        
        # Wrap around to the first node
        return self.ring[self.sorted_keys[0]]
    
    def _hash(self, key):
        return hashlib.md5(key.encode()).hexdigest()
```

---

## Load Balancing Strategies

### Load Balancer Types and Algorithms

**Layer 4 (Transport Layer) Load Balancing**:
```nginx
# HAProxy configuration
global
    maxconn 4096
    log stdout local0 info

defaults
    mode tcp
    timeout connect 5000ms
    timeout client 50000ms
    timeout server 50000ms
    
frontend web_frontend
    bind *:80
    default_backend web_servers

backend web_servers
    balance roundrobin
    option tcp-check
    
    server web1 192.168.1.10:8080 check inter 5s rise 2 fall 3
    server web2 192.168.1.11:8080 check inter 5s rise 2 fall 3
    server web3 192.168.1.12:8080 check inter 5s rise 2 fall 3
    server web4 192.168.1.13:8080 check inter 5s rise 2 fall 3

# Weighted Round Robin
backend web_servers_weighted
    balance roundrobin
    server web1 192.168.1.10:8080 weight 3 check
    server web2 192.168.1.11:8080 weight 2 check  
    server web3 192.168.1.12:8080 weight 1 check

# Least Connections
backend web_servers_leastconn
    balance leastconn
    server web1 192.168.1.10:8080 check
    server web2 192.168.1.11:8080 check
    server web3 192.168.1.12:8080 check
```

**Layer 7 (Application Layer) Load Balancing**:
```nginx
# Nginx configuration
upstream backend_api {
    least_conn;
    server api1.example.com:8080 weight=3 max_fails=3 fail_timeout=30s;
    server api2.example.com:8080 weight=2 max_fails=3 fail_timeout=30s;
    server api3.example.com:8080 weight=1 max_fails=3 fail_timeout=30s;
    
    # Health checks
    keepalive 32;
}

upstream backend_static {
    server static1.example.com:8080;
    server static2.example.com:8080;
    server static3.example.com:8080;
}

server {
    listen 80;
    server_name example.com;
    
    # Route API requests
    location /api/ {
        proxy_pass http://backend_api;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # Connection pooling
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        
        # Timeouts
        proxy_connect_timeout 5s;
        proxy_send_timeout 10s;
        proxy_read_timeout 30s;
        
        # Retry logic
        proxy_next_upstream error timeout invalid_header http_500 http_502 http_503;
        proxy_next_upstream_tries 3;
        proxy_next_upstream_timeout 10s;
    }
    
    # Route static content
    location /static/ {
        proxy_pass http://backend_static;
        proxy_cache static_cache;
        proxy_cache_valid 200 1h;
        proxy_cache_use_stale error timeout updating http_500 http_502 http_503 http_504;
    }
    
    # Geographic routing
    location /api/v1/ {
        if ($geoip_country_code = US) {
            proxy_pass http://us_backend;
        }
        if ($geoip_country_code = EU) {
            proxy_pass http://eu_backend;
        }
        proxy_pass http://global_backend;
    }
}

# Caching configuration
proxy_cache_path /var/cache/nginx/static levels=1:2 keys_zone=static_cache:10m 
                 max_size=1g inactive=60m use_temp_path=off;
```

**Advanced Load Balancing with Consistent Hashing**:
```python
import hashlib
from typing import List, Optional

class ConsistentHashLoadBalancer:
    def __init__(self, servers: List[str], replicas: int = 150):
        self.replicas = replicas
        self.ring = {}
        self.sorted_keys = []
        self.servers = set()
        
        for server in servers:
            self.add_server(server)
    
    def add_server(self, server: str):
        """Add a server to the hash ring"""
        if server in self.servers:
            return
            
        self.servers.add(server)
        for i in range(self.replicas):
            virtual_key = f"{server}:{i}"
            hash_value = self._hash(virtual_key)
            self.ring[hash_value] = server
            self.sorted_keys.append(hash_value)
        
        self.sorted_keys.sort()
    
    def remove_server(self, server: str):
        """Remove a server from the hash ring"""
        if server not in self.servers:
            return
            
        self.servers.remove(server)
        for i in range(self.replicas):
            virtual_key = f"{server}:{i}"
            hash_value = self._hash(virtual_key)
            if hash_value in self.ring:
                del self.ring[hash_value]
                self.sorted_keys.remove(hash_value)
    
    def get_server(self, key: str) -> Optional[str]:
        """Get the server for a given key"""
        if not self.ring:
            return None
        
        hash_value = self._hash(key)
        
        # Find the first server clockwise
        for ring_key in self.sorted_keys:
            if hash_value <= ring_key:
                return self.ring[ring_key]
        
        # Wrap around to the first server
        return self.ring[self.sorted_keys[0]]
    
    def _hash(self, key: str) -> int:
        """Generate hash value for a key"""
        return int(hashlib.md5(key.encode()).hexdigest(), 16)
    
    def get_distribution(self, keys: List[str]) -> dict:
        """Analyze load distribution across servers"""
        distribution = {server: 0 for server in self.servers}
        
        for key in keys:
            server = self.get_server(key)
            if server:
                distribution[server] += 1
        
        return distribution

# Usage example
lb = ConsistentHashLoadBalancer([
    "server1.example.com",
    "server2.example.com", 
    "server3.example.com"
])

# Route requests based on user ID for sticky sessions
def route_request(user_id: str, request_data: dict):
    target_server = lb.get_server(user_id)
    return send_request(target_server, request_data)

# Handle server failures gracefully
def handle_server_failure(failed_server: str):
    lb.remove_server(failed_server)
    print(f"Removed {failed_server} from load balancer")
    
def handle_server_recovery(recovered_server: str):
    lb.add_server(recovered_server) 
    print(f"Added {recovered_server} back to load balancer")
```

### Service Discovery Integration

**Consul + Nginx Dynamic Upstream**:
```lua
-- nginx.conf with lua integration
http {
    lua_shared_dict upstream_cache 10m;
    
    upstream dynamic_backend {
        server 127.0.0.1:1 down;  # placeholder
        balancer_by_lua_block {
            local balancer = require "ngx.balancer"
            local consul = require "consul"
            
            -- Get servers from Consul
            local servers = consul.get_healthy_servers("web-service")
            if not servers or #servers == 0 then
                ngx.log(ngx.ERR, "No healthy servers found")
                return ngx.exit(502)
            end
            
            -- Simple round-robin
            local upstream_cache = ngx.shared.upstream_cache
            local counter = upstream_cache:get("counter") or 0
            counter = (counter + 1) % #servers
            upstream_cache:set("counter", counter)
            
            local server = servers[counter + 1]
            local ok, err = balancer.set_current_peer(server.address, server.port)
            if not ok then
                ngx.log(ngx.ERR, "Failed to set peer: ", err)
                return ngx.exit(500)
            end
        }
    }
}
```

---

## Caching Strategies

### Multi-Level Caching Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Browser       │    │   CDN           │    │   Load Balancer │
│   Cache         │    │   (CloudFlare)  │    │   (Nginx)       │
│   (5 min TTL)   │────▶   (1 hour TTL)  │────▶   (Reverse     │
└─────────────────┘    └─────────────────┘    │   Proxy Cache)  │
                                              └─────────────────┘
                                                       │
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Database      │    │   Application   │    │   Application   │
│   (PostgreSQL)  │◀───│   Cache (Redis) │◀───│   Server        │
│                 │    │   (30 min TTL)  │    │   (In-memory)   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### Cache Patterns Implementation

**Cache-Aside (Lazy Loading)**:
```python
import redis
import json
from typing import Optional, Any
from functools import wraps

class CacheManager:
    def __init__(self, redis_client: redis.Redis, default_ttl: int = 3600):
        self.redis = redis_client
        self.default_ttl = default_ttl
    
    def get(self, key: str) -> Optional[Any]:
        """Get value from cache"""
        try:
            value = self.redis.get(key)
            if value:
                return json.loads(value.decode('utf-8'))
        except Exception as e:
            print(f"Cache get error: {e}")
        return None
    
    def set(self, key: str, value: Any, ttl: int = None) -> bool:
        """Set value in cache"""
        try:
            ttl = ttl or self.default_ttl
            serialized = json.dumps(value, default=str)
            return self.redis.setex(key, ttl, serialized)
        except Exception as e:
            print(f"Cache set error: {e}")
            return False
    
    def delete(self, key: str) -> bool:
        """Delete value from cache"""
        try:
            return bool(self.redis.delete(key))
        except Exception as e:
            print(f"Cache delete error: {e}")
            return False
    
    def exists(self, key: str) -> bool:
        """Check if key exists in cache"""
        try:
            return bool(self.redis.exists(key))
        except Exception as e:
            print(f"Cache exists error: {e}")
            return False

def cache_aside(cache_key_func, ttl=3600):
    """Decorator for cache-aside pattern"""
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            # Generate cache key
            cache_key = cache_key_func(*args, **kwargs)
            
            # Try to get from cache
            cached_value = cache_manager.get(cache_key)
            if cached_value is not None:
                return cached_value
            
            # Not in cache, fetch from source
            result = func(*args, **kwargs)
            
            # Store in cache
            cache_manager.set(cache_key, result, ttl)
            
            return result
        return wrapper
    return decorator

# Usage example
@cache_aside(
    cache_key_func=lambda user_id: f"user:profile:{user_id}",
    ttl=1800  # 30 minutes
)
def get_user_profile(user_id: str) -> dict:
    # Expensive database query
    return database.query(
        "SELECT id, name, email, preferences FROM users WHERE id = ?",
        user_id
    )

# Complex cache key generation
@cache_aside(
    cache_key_func=lambda filters, page, size: f"products:{hash(str(sorted(filters.items())))}:{page}:{size}",
    ttl=900  # 15 minutes
)
def search_products(filters: dict, page: int = 1, size: int = 20) -> dict:
    # Complex search query
    return product_search_service.search(filters, page, size)
```

**Write-Through Cache**:
```python
class WriteThoughCache:
    def __init__(self, cache_manager: CacheManager, database):
        self.cache = cache_manager
        self.db = database
    
    def create_user(self, user_data: dict) -> dict:
        # Write to database first
        user = self.db.create_user(user_data)
        
        # Then write to cache
        cache_key = f"user:profile:{user['id']}"
        self.cache.set(cache_key, user, ttl=3600)
        
        return user
    
    def update_user(self, user_id: str, update_data: dict) -> dict:
        # Update database
        updated_user = self.db.update_user(user_id, update_data)
        
        # Update cache
        cache_key = f"user:profile:{user_id}"
        self.cache.set(cache_key, updated_user, ttl=3600)
        
        # Invalidate related caches
        self._invalidate_user_related_caches(user_id)
        
        return updated_user
    
    def delete_user(self, user_id: str) -> bool:
        # Delete from database
        success = self.db.delete_user(user_id)
        
        if success:
            # Remove from cache
            cache_key = f"user:profile:{user_id}"
            self.cache.delete(cache_key)
            
            # Invalidate related caches
            self._invalidate_user_related_caches(user_id)
        
        return success
    
    def _invalidate_user_related_caches(self, user_id: str):
        """Invalidate caches that depend on user data"""
        patterns = [
            f"user:orders:{user_id}*",
            f"user:recommendations:{user_id}*",
            f"user:dashboard:{user_id}*"
        ]
        
        for pattern in patterns:
            keys = self.cache.redis.keys(pattern)
            if keys:
                self.cache.redis.delete(*keys)
```

**Cache Warming and Preloading**:
```python
import asyncio
from concurrent.futures import ThreadPoolExecutor
from typing import List

class CacheWarmer:
    def __init__(self, cache_manager: CacheManager, database):
        self.cache = cache_manager
        self.db = database
        self.executor = ThreadPoolExecutor(max_workers=10)
    
    def warm_popular_products(self, limit: int = 1000):
        """Preload popular products into cache"""
        popular_products = self.db.get_popular_products(limit)
        
        for product in popular_products:
            cache_key = f"product:{product['id']}"
            self.cache.set(cache_key, product, ttl=3600)
        
        print(f"Warmed cache with {len(popular_products)} popular products")
    
    def warm_user_data(self, user_ids: List[str]):
        """Preload user data for active users"""
        
        def load_user_data(user_id: str):
            try:
                # Load user profile
                profile = self.db.get_user_profile(user_id)
                if profile:
                    self.cache.set(f"user:profile:{user_id}", profile, ttl=1800)
                
                # Load recent orders
                orders = self.db.get_recent_orders(user_id, limit=10)
                if orders:
                    self.cache.set(f"user:orders:{user_id}", orders, ttl=900)
                
                # Load recommendations
                recommendations = self.recommendation_service.get_recommendations(user_id)
                if recommendations:
                    self.cache.set(f"user:recommendations:{user_id}", recommendations, ttl=1800)
                    
            except Exception as e:
                print(f"Error warming cache for user {user_id}: {e}")
        
        # Load user data in parallel
        futures = [
            self.executor.submit(load_user_data, user_id)
            for user_id in user_ids
        ]
        
        # Wait for completion
        for future in futures:
            future.result()
        
        print(f"Warmed cache for {len(user_ids)} users")
    
    async def continuous_cache_warming(self):
        """Continuously warm cache with fresh data"""
        while True:
            try:
                # Get active users from last hour
                active_users = self.analytics_service.get_active_users(hours=1)
                
                # Warm their data
                self.warm_user_data([user['id'] for user in active_users[:500]])
                
                # Refresh popular content
                self.warm_popular_products()
                
                # Sleep before next warming cycle
                await asyncio.sleep(900)  # 15 minutes
                
            except Exception as e:
                print(f"Cache warming error: {e}")
                await asyncio.sleep(300)  # 5 minutes on error
```

### Distributed Caching with Redis Cluster

**Redis Cluster Configuration**:
```yaml
# redis-cluster.conf
port 7000
cluster-enabled yes
cluster-config-file nodes.conf
cluster-node-timeout 5000
appendonly yes
appendfsync everysec
save 900 1
save 300 10
save 60 10000

# Memory optimization
maxmemory 2gb
maxmemory-policy allkeys-lru
maxmemory-samples 10

# Network optimization  
tcp-keepalive 300
timeout 0
tcp-nodelay yes

# Persistence
dir /var/lib/redis
dbfilename dump.rdb
```

**Redis Cluster Client**:
```python
import rediscluster
from typing import Dict, List, Optional
import json
import hashlib

class RedisClusterCache:
    def __init__(self, startup_nodes: List[Dict[str, any]]):
        self.cluster = rediscluster.RedisCluster(
            startup_nodes=startup_nodes,
            decode_responses=True,
            skip_full_coverage_check=True,
            max_connections=100,
            socket_timeout=5,
            socket_connect_timeout=5,
            socket_keepalive=True,
            health_check_interval=30
        )
    
    def set_with_tags(self, key: str, value: any, ttl: int = 3600, tags: List[str] = None):
        """Set value with tags for bulk invalidation"""
        pipeline = self.cluster.pipeline()
        
        # Set the main value
        serialized_value = json.dumps(value, default=str)
        pipeline.setex(key, ttl, serialized_value)
        
        # Add to tag sets for bulk invalidation
        if tags:
            for tag in tags:
                tag_key = f"tag:{tag}"
                pipeline.sadd(tag_key, key)
                pipeline.expire(tag_key, ttl + 3600)  # Tag TTL longer than value TTL
        
        pipeline.execute()
    
    def get(self, key: str) -> Optional[any]:
        """Get value from cache"""
        try:
            value = self.cluster.get(key)
            return json.loads(value) if value else None
        except Exception as e:
            print(f"Cache get error for key {key}: {e}")
            return None
    
    def invalidate_by_tag(self, tag: str) -> int:
        """Invalidate all cache entries with a specific tag"""
        tag_key = f"tag:{tag}"
        
        # Get all keys with this tag
        keys = self.cluster.smembers(tag_key)
        
        if keys:
            # Delete all tagged keys
            pipeline = self.cluster.pipeline()
            for key in keys:
                pipeline.delete(key)
            pipeline.delete(tag_key)  # Remove the tag set itself
            pipeline.execute()
            
            return len(keys)
        
        return 0
    
    def mget_with_fallback(self, keys: List[str], fallback_func) -> Dict[str, any]:
        """Multi-get with fallback for cache misses"""
        # Try to get all values from cache
        cached_values = {}
        cache_misses = []
        
        pipeline = self.cluster.pipeline()
        for key in keys:
            pipeline.get(key)
        
        results = pipeline.execute()
        
        for i, (key, result) in enumerate(zip(keys, results)):
            if result:
                try:
                    cached_values[key] = json.loads(result)
                except json.JSONDecodeError:
                    cache_misses.append(key)
            else:
                cache_misses.append(key)
        
        # Fetch missing values
        if cache_misses:
            fallback_values = fallback_func(cache_misses)
            
            # Store fallback values in cache
            pipeline = self.cluster.pipeline()
            for key, value in fallback_values.items():
                serialized = json.dumps(value, default=str)
                pipeline.setex(key, 3600, serialized)
                cached_values[key] = value
            
            pipeline.execute()
        
        return cached_values

# Usage example
cluster_cache = RedisClusterCache([
    {"host": "redis-1", "port": 7000},
    {"host": "redis-2", "port": 7000},
    {"host": "redis-3", "port": 7000}
])

# Cache with tags for bulk invalidation
def cache_user_data(user_id: str, user_data: dict):
    cache_key = f"user:profile:{user_id}"
    tags = ["users", f"user:{user_id}", f"role:{user_data.get('role')}"]
    
    cluster_cache.set_with_tags(cache_key, user_data, ttl=1800, tags=tags)

# Bulk invalidation when user role changes
def update_user_role(user_id: str, new_role: str):
    database.update_user_role(user_id, new_role)
    
    # Invalidate all cache entries for this user
    cluster_cache.invalidate_by_tag(f"user:{user_id}")
```

---

## Database Design & Sharding

### Database Scaling Strategies

**Read Replicas**:
```python
import random
from typing import List
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

class DatabaseCluster:
    def __init__(self, master_url: str, replica_urls: List[str]):
        # Master for writes
        self.master_engine = create_engine(
            master_url,
            pool_size=20,
            max_overflow=40,
            pool_pre_ping=True,
            pool_recycle=3600
        )
        self.master_session = sessionmaker(bind=self.master_engine)
        
        # Read replicas
        self.replica_engines = [
            create_engine(
                url,
                pool_size=10,
                max_overflow=20,
                pool_pre_ping=True,
                pool_recycle=3600
            )
            for url in replica_urls
        ]
        self.replica_sessions = [
            sessionmaker(bind=engine) for engine in self.replica_engines
        ]
    
    def get_write_session(self):
        """Get session for write operations"""
        return self.master_session()
    
    def get_read_session(self):
        """Get session for read operations (load balanced across replicas)"""
        if not self.replica_sessions:
            return self.master_session()
        
        # Random load balancing across read replicas
        session_factory = random.choice(self.replica_sessions)
        return session_factory()
    
    def execute_read_query(self, query: str, params: dict = None):
        """Execute read query on replica"""
        with self.get_read_session() as session:
            return session.execute(query, params or {}).fetchall()
    
    def execute_write_query(self, query: str, params: dict = None):
        """Execute write query on master"""
        with self.get_write_session() as session:
            try:
                result = session.execute(query, params or {})
                session.commit()
                return result
            except Exception:
                session.rollback()
                raise

# Repository pattern with read/write separation
class UserRepository:
    def __init__(self, db_cluster: DatabaseCluster):
        self.db = db_cluster
    
    def create_user(self, user_data: dict) -> dict:
        """Create user (write operation)"""
        query = """
        INSERT INTO users (id, email, name, created_at)
        VALUES (%(id)s, %(email)s, %(name)s, NOW())
        RETURNING *
        """
        result = self.db.execute_write_query(query, user_data)
        return dict(result.fetchone())
    
    def get_user(self, user_id: str) -> dict:
        """Get user (read operation)"""
        query = "SELECT * FROM users WHERE id = %(user_id)s"
        result = self.db.execute_read_query(query, {"user_id": user_id})
        return dict(result[0]) if result else None
    
    def search_users(self, filters: dict, limit: int = 20) -> List[dict]:
        """Search users (read operation)"""
        where_clauses = []
        params = {"limit": limit}
        
        if filters.get("email"):
            where_clauses.append("email ILIKE %(email_pattern)s")
            params["email_pattern"] = f"%{filters['email']}%"
        
        if filters.get("role"):
            where_clauses.append("role = %(role)s")
            params["role"] = filters["role"]
        
        where_sql = " AND ".join(where_clauses) if where_clauses else "1=1"
        query = f"""
        SELECT id, email, name, role, created_at
        FROM users
        WHERE {where_sql}
        ORDER BY created_at DESC
        LIMIT %(limit)s
        """
        
        results = self.db.execute_read_query(query, params)
        return [dict(row) for row in results]
```

**Database Sharding Implementation**:
```python
import hashlib
from typing import Dict, List, Optional, Any
from dataclasses import dataclass

@dataclass
class ShardConfig:
    shard_id: str
    database_url: str
    weight: int = 1
    is_active: bool = True

class ShardManager:
    def __init__(self, shard_configs: List[ShardConfig]):
        self.shards = {}
        self.shard_ring = {}
        
        for config in shard_configs:
            if config.is_active:
                # Create database connection for each shard
                engine = create_engine(
                    config.database_url,
                    pool_size=10,
                    max_overflow=20,
                    pool_pre_ping=True
                )
                self.shards[config.shard_id] = {
                    'engine': engine,
                    'session': sessionmaker(bind=engine),
                    'config': config
                }
                
                # Add to consistent hash ring
                for i in range(config.weight * 100):  # Virtual nodes
                    virtual_key = f"{config.shard_id}:{i}"
                    hash_value = self._hash(virtual_key)
                    self.shard_ring[hash_value] = config.shard_id
        
        self.sorted_ring_keys = sorted(self.shard_ring.keys())
    
    def get_shard(self, shard_key: str) -> str:
        """Get shard ID for a given key"""
        if not self.shard_ring:
            raise Exception("No active shards available")
        
        hash_value = self._hash(shard_key)
        
        # Find first shard in ring
        for ring_key in self.sorted_ring_keys:
            if hash_value <= ring_key:
                return self.shard_ring[ring_key]
        
        # Wrap around to first shard
        return self.shard_ring[self.sorted_ring_keys[0]]
    
    def get_session(self, shard_key: str):
        """Get database session for shard"""
        shard_id = self.get_shard(shard_key)
        return self.shards[shard_id]['session']()
    
    def get_all_shards(self) -> List[str]:
        """Get list of all active shard IDs"""
        return list(self.shards.keys())
    
    def _hash(self, key: str) -> int:
        return int(hashlib.md5(key.encode()).hexdigest(), 16)

class ShardedUserRepository:
    def __init__(self, shard_manager: ShardManager):
        self.shard_manager = shard_manager
    
    def create_user(self, user_data: dict) -> dict:
        """Create user in appropriate shard"""
        user_id = user_data['id']
        
        with self.shard_manager.get_session(user_id) as session:
            try:
                query = text("""
                INSERT INTO users (id, email, name, shard_key, created_at)
                VALUES (:id, :email, :name, :shard_key, NOW())
                RETURNING *
                """)
                
                user_data['shard_key'] = user_id  # Store shard key for migrations
                result = session.execute(query, user_data)
                session.commit()
                
                return dict(result.fetchone())
            except Exception:
                session.rollback()
                raise
    
    def get_user(self, user_id: str) -> Optional[dict]:
        """Get user from appropriate shard"""
        with self.shard_manager.get_session(user_id) as session:
            query = text("SELECT * FROM users WHERE id = :user_id")
            result = session.execute(query, {"user_id": user_id})
            row = result.fetchone()
            return dict(row) if row else None
    
    def update_user(self, user_id: str, update_data: dict) -> dict:
        """Update user in appropriate shard"""
        with self.shard_manager.get_session(user_id) as session:
            try:
                set_clauses = [f"{key} = :{key}" for key in update_data.keys()]
                set_sql = ", ".join(set_clauses)
                
                query = text(f"""
                UPDATE users
                SET {set_sql}, updated_at = NOW()
                WHERE id = :user_id
                RETURNING *
                """)
                
                update_data['user_id'] = user_id
                result = session.execute(query, update_data)
                session.commit()
                
                row = result.fetchone()
                return dict(row) if row else None
            except Exception:
                session.rollback()
                raise
    
    def search_users_across_shards(self, filters: dict, limit: int = 20) -> List[dict]:
        """Search users across all shards (expensive operation)"""
        all_results = []
        per_shard_limit = limit // len(self.shard_manager.get_all_shards()) + 1
        
        for shard_id in self.shard_manager.get_all_shards():
            with self.shard_manager.shards[shard_id]['session']() as session:
                # Build query based on filters
                where_clauses = []
                params = {"limit": per_shard_limit}
                
                if filters.get("email"):
                    where_clauses.append("email ILIKE :email_pattern")
                    params["email_pattern"] = f"%{filters['email']}%"
                
                where_sql = " AND ".join(where_clauses) if where_clauses else "1=1"
                query = text(f"""
                SELECT id, email, name, created_at
                FROM users
                WHERE {where_sql}
                ORDER BY created_at DESC
                LIMIT :limit
                """)
                
                results = session.execute(query, params)
                shard_results = [dict(row) for row in results.fetchall()]
                all_results.extend(shard_results)
        
        # Sort and limit final results
        all_results.sort(key=lambda x: x['created_at'], reverse=True)
        return all_results[:limit]

# Cross-shard transaction handling
class DistributedTransactionManager:
    def __init__(self, shard_manager: ShardManager):
        self.shard_manager = shard_manager
    
    def execute_distributed_transaction(self, operations: List[Dict[str, Any]]):
        """Execute operations across multiple shards with 2-phase commit"""
        
        # Phase 1: Prepare all transactions
        prepared_transactions = {}
        
        try:
            for operation in operations:
                shard_key = operation['shard_key']
                shard_id = self.shard_manager.get_shard(shard_key)
                
                if shard_id not in prepared_transactions:
                    prepared_transactions[shard_id] = self.shard_manager.get_session(shard_key)
                
                session = prepared_transactions[shard_id]
                
                # Execute operation but don't commit
                if operation['type'] == 'insert':
                    session.execute(text(operation['query']), operation['params'])
                elif operation['type'] == 'update':
                    session.execute(text(operation['query']), operation['params'])
                elif operation['type'] == 'delete':
                    session.execute(text(operation['query']), operation['params'])
            
            # Phase 2: Commit all transactions
            for session in prepared_transactions.values():
                session.commit()
                
        except Exception as e:
            # Rollback all transactions
            for session in prepared_transactions.values():
                session.rollback()
            raise e
        finally:
            # Close all sessions
            for session in prepared_transactions.values():
                session.close()
```

---

## CAP Theorem & Consistency

### Consistency Models

**Strong Consistency (ACID)**:
```python
# Traditional RDBMS with strict consistency
class BankingService:
    def __init__(self, database):
        self.db = database
    
    def transfer_money(self, from_account: str, to_account: str, amount: float):
        """Money transfer with strong consistency guarantees"""
        with self.db.transaction() as tx:
            # Lock accounts to prevent concurrent modifications
            from_balance = tx.execute(
                "SELECT balance FROM accounts WHERE id = ? FOR UPDATE",
                from_account
            ).scalar()
            
            to_balance = tx.execute(
                "SELECT balance FROM accounts WHERE id = ? FOR UPDATE", 
                to_account
            ).scalar()
            
            # Validate sufficient funds
            if from_balance < amount:
                raise InsufficientFundsError("Insufficient balance")
            
            # Update balances atomically
            tx.execute(
                "UPDATE accounts SET balance = balance - ? WHERE id = ?",
                amount, from_account
            )
            
            tx.execute(
                "UPDATE accounts SET balance = balance + ? WHERE id = ?",
                amount, to_account
            )
            
            # Log transaction
            tx.execute(
                "INSERT INTO transactions (from_account, to_account, amount, timestamp) VALUES (?, ?, ?, NOW())",
                from_account, to_account, amount
            )
            
            # Transaction automatically committed when context exits
            return {"status": "success", "transaction_id": tx.lastrowid}
```

**Eventual Consistency**:
```python
import uuid
import time
from typing import List, Dict, Any
from dataclasses import dataclass, asdict
from enum import Enum

class EventType(Enum):
    ACCOUNT_DEBITED = "account_debited"
    ACCOUNT_CREDITED = "account_credited"
    TRANSFER_INITIATED = "transfer_initiated"
    TRANSFER_COMPLETED = "transfer_completed"

@dataclass
class Event:
    id: str
    event_type: EventType
    aggregate_id: str
    data: Dict[str, Any]
    timestamp: float
    version: int

class EventStore:
    def __init__(self):
        self.events = []  # In production, use distributed event store
        self.snapshots = {}
    
    def append_events(self, aggregate_id: str, events: List[Event], expected_version: int):
        """Append events to stream with optimistic concurrency control"""
        current_version = self.get_current_version(aggregate_id)
        
        if current_version != expected_version:
            raise ConcurrencyError(f"Expected version {expected_version}, got {current_version}")
        
        for i, event in enumerate(events):
            event.version = current_version + i + 1
            self.events.append(event)
    
    def get_events(self, aggregate_id: str, from_version: int = 0) -> List[Event]:
        """Get events for aggregate starting from version"""
        return [
            event for event in self.events
            if event.aggregate_id == aggregate_id and event.version > from_version
        ]
    
    def get_current_version(self, aggregate_id: str) -> int:
        """Get current version of aggregate"""
        events = [e for e in self.events if e.aggregate_id == aggregate_id]
        return max((e.version for e in events), default=0)

class Account:
    def __init__(self, account_id: str):
        self.id = account_id
        self.balance = 0.0
        self.version = 0
        self.pending_events = []
    
    def debit(self, amount: float, transaction_id: str):
        """Debit account (may go negative temporarily)"""
        if amount <= 0:
            raise ValueError("Amount must be positive")
        
        event = Event(
            id=str(uuid.uuid4()),
            event_type=EventType.ACCOUNT_DEBITED,
            aggregate_id=self.id,
            data={
                "amount": amount,
                "transaction_id": transaction_id,
                "previous_balance": self.balance
            },
            timestamp=time.time(),
            version=0  # Will be set by event store
        )
        
        self.apply_event(event)
        self.pending_events.append(event)
    
    def credit(self, amount: float, transaction_id: str):
        """Credit account"""
        if amount <= 0:
            raise ValueError("Amount must be positive")
        
        event = Event(
            id=str(uuid.uuid4()),
            event_type=EventType.ACCOUNT_CREDITED,
            aggregate_id=self.id,
            data={
                "amount": amount,
                "transaction_id": transaction_id,
                "previous_balance": self.balance
            },
            timestamp=time.time(),
            version=0
        )
        
        self.apply_event(event)
        self.pending_events.append(event)
    
    def apply_event(self, event: Event):
        """Apply event to update account state"""
        if event.event_type == EventType.ACCOUNT_DEBITED:
            self.balance -= event.data["amount"]
        elif event.event_type == EventType.ACCOUNT_CREDITED:
            self.balance += event.data["amount"]
        
        self.version = event.version
    
    def get_pending_events(self) -> List[Event]:
        """Get events that haven't been persisted yet"""
        events = self.pending_events.copy()
        self.pending_events.clear()
        return events

class EventuallyConsistentBankingService:
    def __init__(self, event_store: EventStore, event_bus):
        self.event_store = event_store
        self.event_bus = event_bus
        self.accounts = {}  # In-memory cache
    
    def initiate_transfer(self, from_account_id: str, to_account_id: str, amount: float) -> str:
        """Initiate money transfer with eventual consistency"""
        transaction_id = str(uuid.uuid4())
        
        # Load accounts
        from_account = self.load_account(from_account_id)
        to_account = self.load_account(to_account_id)
        
        # Debit source account (may go negative temporarily)
        from_account.debit(amount, transaction_id)
        
        # Credit destination account
        to_account.credit(amount, transaction_id)
        
        # Persist events
        self.save_account(from_account)
        self.save_account(to_account)
        
        # Publish events for eventual consistency reconciliation
        self.event_bus.publish(TransferInitiatedEvent(
            transaction_id=transaction_id,
            from_account=from_account_id,
            to_account=to_account_id,
            amount=amount
        ))
        
        return transaction_id
    
    def load_account(self, account_id: str) -> Account:
        """Load account from events"""
        if account_id not in self.accounts:
            account = Account(account_id)
            
            # Replay all events to rebuild state
            events = self.event_store.get_events(account_id)
            for event in events:
                account.apply_event(event)
            
            self.accounts[account_id] = account
        
        return self.accounts[account_id]
    
    def save_account(self, account: Account):
        """Save account events to event store"""
        pending_events = account.get_pending_events()
        if pending_events:
            self.event_store.append_events(
                account.id, 
                pending_events, 
                account.version - len(pending_events)
            )

# Background reconciliation process
class ReconciliationService:
    def __init__(self, banking_service: EventuallyConsistentBankingService):
        self.banking_service = banking_service
    
    async def reconcile_negative_balances(self):
        """Periodic reconciliation of negative balances"""
        while True:
            try:
                # Find accounts with negative balances
                negative_accounts = self.find_negative_balance_accounts()
                
                for account_id in negative_accounts:
                    await self.reconcile_account(account_id)
                
                await asyncio.sleep(60)  # Run every minute
                
            except Exception as e:
                print(f"Reconciliation error: {e}")
                await asyncio.sleep(10)
    
    def find_negative_balance_accounts(self) -> List[str]:
        """Find accounts with negative balances that need reconciliation"""
        # In practice, this would query a read model or database
        negative_accounts = []
        
        for account_id, account in self.banking_service.accounts.items():
            if account.balance < 0:
                negative_accounts.append(account_id)
        
        return negative_accounts
    
    async def reconcile_account(self, account_id: str):
        """Reconcile individual account"""
        # Check if negative balance is due to insufficient funds
        # Implement business logic for handling overdrafts
        # Could trigger notifications, freeze accounts, etc.
        pass
```

**BASE (Basically Available, Soft state, Eventual consistency)**:
```python
from typing import Set
import asyncio

class DistributedCounter:
    """Eventually consistent distributed counter using CRDT (Conflict-free Replicated Data Type)"""
    
    def __init__(self, replica_id: str, initial_value: int = 0):
        self.replica_id = replica_id
        self.value = initial_value
        self.vector_clock = {replica_id: 0}
        self.known_replicas: Set[str] = {replica_id}
    
    def increment(self, delta: int = 1):
        """Increment counter locally"""
        self.value += delta
        self.vector_clock[self.replica_id] += 1
    
    def merge(self, other_counter: 'DistributedCounter'):
        """Merge state from another replica"""
        # Add unknown replicas
        for replica_id in other_counter.known_replicas:
            if replica_id not in self.known_replicas:
                self.known_replicas.add(replica_id)
                self.vector_clock[replica_id] = 0
        
        # Merge vector clocks and compute delta
        delta = 0
        for replica_id, other_clock in other_counter.vector_clock.items():
            if replica_id not in self.vector_clock:
                self.vector_clock[replica_id] = 0
            
            if other_clock > self.vector_clock[replica_id]:
                # Calculate increment from this replica since last sync
                delta += (other_clock - self.vector_clock[replica_id])
                self.vector_clock[replica_id] = other_clock
        
        self.value += delta
    
    def get_state(self) -> dict:
        """Get current state for replication"""
        return {
            "replica_id": self.replica_id,
            "value": self.value,
            "vector_clock": self.vector_clock.copy(),
            "known_replicas": self.known_replicas.copy()
        }

class DistributedCache:
    """Eventually consistent distributed cache with anti-entropy"""
    
    def __init__(self, node_id: str, peers: List[str]):
        self.node_id = node_id
        self.peers = peers
        self.data = {}
        self.vector_clocks = {}
        self.tombstones = {}  # For deleted keys
    
    def put(self, key: str, value: Any, ttl: int = 3600):
        """Put value in cache"""
        timestamp = time.time()
        
        self.data[key] = {
            "value": value,
            "timestamp": timestamp,
            "ttl": ttl,
            "node_id": self.node_id
        }
        
        # Update vector clock
        if key not in self.vector_clocks:
            self.vector_clocks[key] = {}
        if self.node_id not in self.vector_clocks[key]:
            self.vector_clocks[key][self.node_id] = 0
        
        self.vector_clocks[key][self.node_id] += 1
    
    def get(self, key: str) -> Optional[Any]:
        """Get value from cache"""
        if key in self.data:
            entry = self.data[key]
            
            # Check TTL
            if time.time() - entry["timestamp"] < entry["ttl"]:
                return entry["value"]
            else:
                # Expired, remove from cache
                del self.data[key]
        
        return None
    
    def delete(self, key: str):
        """Delete key from cache"""
        if key in self.data:
            del self.data[key]
        
        # Add tombstone
        self.tombstones[key] = {
            "timestamp": time.time(),
            "node_id": self.node_id
        }
        
        # Update vector clock for deletion
        if key not in self.vector_clocks:
            self.vector_clocks[key] = {}
        if self.node_id not in self.vector_clocks[key]:
            self.vector_clocks[key][self.node_id] = 0
        
        self.vector_clocks[key][self.node_id] += 1
    
    async def anti_entropy_sync(self):
        """Background process to sync with peers"""
        while True:
            try:
                for peer in self.peers:
                    await self.sync_with_peer(peer)
                
                await asyncio.sleep(30)  # Sync every 30 seconds
                
            except Exception as e:
                print(f"Anti-entropy sync error: {e}")
                await asyncio.sleep(10)
    
    async def sync_with_peer(self, peer_address: str):
        """Sync state with a specific peer"""
        try:
            # In practice, this would make HTTP/gRPC calls
            peer_state = await self.fetch_peer_state(peer_address)
            
            # Merge peer data
            for key, peer_entry in peer_state["data"].items():
                self.merge_key(key, peer_entry, peer_state["vector_clocks"].get(key, {}))
            
            # Merge tombstones
            for key, peer_tombstone in peer_state["tombstones"].items():
                self.merge_tombstone(key, peer_tombstone)
                
        except Exception as e:
            print(f"Sync with peer {peer_address} failed: {e}")
    
    def merge_key(self, key: str, peer_entry: dict, peer_vector_clock: dict):
        """Merge key from peer using vector clocks for conflict resolution"""
        
        # Check if we should accept the peer's version
        should_accept = False
        
        if key not in self.data:
            should_accept = True
        elif key in self.tombstones:
            # Key was deleted locally, check if peer's version is newer
            if peer_entry["timestamp"] > self.tombstones[key]["timestamp"]:
                should_accept = True
                del self.tombstones[key]
        else:
            # Compare vector clocks
            local_clock = self.vector_clocks.get(key, {})
            
            peer_newer = any(
                peer_vector_clock.get(node, 0) > local_clock.get(node, 0)
                for node in peer_vector_clock.keys()
            )
            
            local_newer = any(
                local_clock.get(node, 0) > peer_vector_clock.get(node, 0)
                for node in local_clock.keys()
            )
            
            if peer_newer and not local_newer:
                should_accept = True
            elif peer_newer and local_newer:
                # Concurrent modification - use timestamp as tie-breaker
                if peer_entry["timestamp"] > self.data[key]["timestamp"]:
                    should_accept = True
        
        if should_accept:
            self.data[key] = peer_entry
            self.vector_clocks[key] = self.merge_vector_clocks(
                self.vector_clocks.get(key, {}),
                peer_vector_clock
            )
    
    def merge_vector_clocks(self, local_clock: dict, peer_clock: dict) -> dict:
        """Merge two vector clocks"""
        merged = local_clock.copy()
        
        for node, peer_version in peer_clock.items():
            merged[node] = max(merged.get(node, 0), peer_version)
        
        return merged
```

---

## High Availability Patterns

### Circuit Breaker with Health Checks

**Advanced Circuit Breaker**:
```python
import asyncio
import time
import statistics
from typing import Dict, List, Callable, Optional
from enum import Enum
from dataclasses import dataclass

class CircuitState(Enum):
    CLOSED = "closed"
    OPEN = "open"
    HALF_OPEN = "half_open"

@dataclass
class CircuitMetrics:
    success_count: int = 0
    failure_count: int = 0
    timeout_count: int = 0
    total_requests: int = 0
    success_rate: float = 0.0
    average_response_time: float = 0.0
    last_failure_time: Optional[float] = None

class AdvancedCircuitBreaker:
    def __init__(
        self,
        failure_threshold: int = 5,
        success_threshold: int = 3,
        timeout_seconds: float = 60.0,
        request_timeout: float = 10.0,
        slow_call_threshold: float = 5.0,
        slow_call_rate_threshold: float = 0.5,
        minimum_throughput: int = 10
    ):
        self.failure_threshold = failure_threshold
        self.success_threshold = success_threshold
        self.timeout_seconds = timeout_seconds
        self.request_timeout = request_timeout
        self.slow_call_threshold = slow_call_threshold
        self.slow_call_rate_threshold = slow_call_rate_threshold
        self.minimum_throughput = minimum_throughput
        
        self.state = CircuitState.CLOSED
        self.metrics = CircuitMetrics()
        self.half_open_success_count = 0
        self.response_times: List[float] = []
        self.state_change_callbacks: List[Callable] = []
        
        # Lock for thread safety
        self._lock = asyncio.Lock()
    
    async def call(self, func: Callable, *args, **kwargs):
        """Execute function with circuit breaker protection"""
        async with self._lock:
            # Check if circuit should transition states
            await self._check_state_transition()
            
            if self.state == CircuitState.OPEN:
                raise CircuitOpenError("Circuit breaker is OPEN")
            
            if self.state == CircuitState.HALF_OPEN and self.half_open_success_count >= self.success_threshold:
                raise CircuitOpenError("Circuit breaker is HALF_OPEN and success threshold reached")
        
        # Execute the function with timeout
        start_time = time.time()
        try:
            result = await asyncio.wait_for(
                func(*args, **kwargs),
                timeout=self.request_timeout
            )
            
            response_time = time.time() - start_time
            await self._record_success(response_time)
            
            return result
            
        except asyncio.TimeoutError:
            response_time = time.time() - start_time
            await self._record_timeout(response_time)
            raise
            
        except Exception as e:
            response_time = time.time() - start_time
            await self._record_failure(response_time)
            raise
    
    async def _record_success(self, response_time: float):
        """Record successful call"""
        async with self._lock:
            self.metrics.success_count += 1
            self.metrics.total_requests += 1
            self.response_times.append(response_time)
            
            # Keep only recent response times (sliding window)
            if len(self.response_times) > 100:
                self.response_times = self.response_times[-100:]
            
            self._update_metrics()
            
            if self.state == CircuitState.HALF_OPEN:
                self.half_open_success_count += 1
                
                if self.half_open_success_count >= self.success_threshold:
                    await self._transition_to_closed()
    
    async def _record_failure(self, response_time: float):
        """Record failed call"""
        async with self._lock:
            self.metrics.failure_count += 1
            self.metrics.total_requests += 1
            self.metrics.last_failure_time = time.time()
            self.response_times.append(response_time)
            
            if len(self.response_times) > 100:
                self.response_times = self.response_times[-100:]
            
            self._update_metrics()
            
            # Check if circuit should open
            if self._should_open_circuit():
                await self._transition_to_open()
    
    async def _record_timeout(self, response_time: float):
        """Record timeout"""
        async with self._lock:
            self.metrics.timeout_count += 1
            self.metrics.failure_count += 1  # Timeouts count as failures
            self.metrics.total_requests += 1
            self.metrics.last_failure_time = time.time()
            self.response_times.append(response_time)
            
            if len(self.response_times) > 100:
                self.response_times = self.response_times[-100:]
            
            self._update_metrics()
            
            if self._should_open_circuit():
                await self._transition_to_open()
    
    def _update_metrics(self):
        """Update calculated metrics"""
        if self.metrics.total_requests > 0:
            self.metrics.success_rate = self.metrics.success_count / self.metrics.total_requests
        
        if self.response_times:
            self.metrics.average_response_time = statistics.mean(self.response_times)
    
    def _should_open_circuit(self) -> bool:
        """Check if circuit should transition to OPEN state"""
        if self.metrics.total_requests < self.minimum_throughput:
            return False
        
        # Check failure rate
        if self.metrics.failure_count >= self.failure_threshold:
            return True
        
        # Check slow call rate
        if self.response_times:
            slow_calls = sum(1 for rt in self.response_times if rt > self.slow_call_threshold)
            slow_call_rate = slow_calls / len(self.response_times)
            
            if slow_call_rate > self.slow_call_rate_threshold:
                return True
        
        return False
    
    async def _check_state_transition(self):
        """Check if circuit should transition from OPEN to HALF_OPEN"""
        if (self.state == CircuitState.OPEN and 
            self.metrics.last_failure_time and
            time.time() - self.metrics.last_failure_time > self.timeout_seconds):
            
            await self._transition_to_half_open()
    
    async def _transition_to_open(self):
        """Transition circuit to OPEN state"""
        old_state = self.state
        self.state = CircuitState.OPEN
        await self._notify_state_change(old_state, self.state)
    
    async def _transition_to_half_open(self):
        """Transition circuit to HALF_OPEN state"""
        old_state = self.state
        self.state = CircuitState.HALF_OPEN
        self.half_open_success_count = 0
        await self._notify_state_change(old_state, self.state)
    
    async def _transition_to_closed(self):
        """Transition circuit to CLOSED state"""
        old_state = self.state
        self.state = CircuitState.CLOSED
        self.half_open_success_count = 0
        
        # Reset metrics for fresh start
        self.metrics = CircuitMetrics()
        self.response_times.clear()
        
        await self._notify_state_change(old_state, self.state)
    
    def add_state_change_listener(self, callback: Callable):
        """Add callback for state changes"""
        self.state_change_callbacks.append(callback)
    
    async def _notify_state_change(self, old_state: CircuitState, new_state: CircuitState):
        """Notify listeners of state changes"""
        for callback in self.state_change_callbacks:
            try:
                await callback(old_state, new_state, self.metrics)
            except Exception as e:
                print(f"Error in state change callback: {e}")

class CircuitOpenError(Exception):
    pass

# Health check integration
class HealthCheckService:
    def __init__(self):
        self.health_checks: Dict[str, Callable] = {}
        self.health_status: Dict[str, bool] = {}
    
    def register_health_check(self, name: str, check_func: Callable):
        """Register a health check function"""
        self.health_checks[name] = check_func
        self.health_status[name] = True
    
    async def run_health_checks(self):
        """Run all health checks periodically"""
        while True:
            try:
                for name, check_func in self.health_checks.items():
                    try:
                        result = await asyncio.wait_for(check_func(), timeout=5.0)
                        self.health_status[name] = bool(result)
                    except Exception as e:
                        print(f"Health check {name} failed: {e}")
                        self.health_status[name] = False
                
                await asyncio.sleep(30)  # Check every 30 seconds
                
            except Exception as e:
                print(f"Health check runner error: {e}")
                await asyncio.sleep(10)
    
    def is_healthy(self, service_name: str = None) -> bool:
        """Check if service is healthy"""
        if service_name:
            return self.health_status.get(service_name, False)
        
        # Overall health - all checks must pass
        return all(self.health_status.values())
    
    def get_health_report(self) -> Dict[str, Any]:
        """Get detailed health report"""
        overall_health = self.is_healthy()
        
        return {
            "status": "healthy" if overall_health else "unhealthy",
            "timestamp": time.time(),
            "checks": {
                name: {
                    "status": "pass" if healthy else "fail",
                    "healthy": healthy
                }
                for name, healthy in self.health_status.items()
            }
        }

# Usage example
async def external_api_call():
    """Simulated external API call"""
    await asyncio.sleep(0.1)  # Simulate network delay
    
    # Simulate occasional failures
    if random.random() < 0.1:
        raise Exception("API Error")
    
    return {"data": "response"}

# Setup circuit breaker with health checks
circuit_breaker = AdvancedCircuitBreaker(
    failure_threshold=3,
    timeout_seconds=30.0,
    request_timeout=5.0
)

health_service = HealthCheckService()

# Register health checks
async def database_health_check():
    # Check database connection
    return database.ping()

async def cache_health_check():
    # Check Redis connection
    return redis_client.ping()

health_service.register_health_check("database", database_health_check)
health_service.register_health_check("cache", cache_health_check)

# Circuit breaker state change handler
async def on_circuit_state_change(old_state, new_state, metrics):
    print(f"Circuit breaker state changed: {old_state} -> {new_state}")
    print(f"Metrics: {metrics}")
    
    # Could trigger alerts, update service discovery, etc.
    if new_state == CircuitState.OPEN:
        await send_alert(f"Circuit breaker opened: {metrics}")

circuit_breaker.add_state_change_listener(on_circuit_state_change)
```

---

## Performance Optimization

### Database Query Optimization

**Query Performance Analysis**:
```sql
-- PostgreSQL query optimization examples

-- 1. Inefficient query (N+1 problem)
SELECT u.id, u.name, u.email
FROM users u
WHERE u.created_at > '2023-01-01';

-- For each user, then query orders separately
SELECT o.id, o.total, o.created_at
FROM orders o 
WHERE o.user_id = ?;

-- Optimized with JOIN
SELECT 
    u.id, u.name, u.email,
    COALESCE(
        JSON_AGG(
            JSON_BUILD_OBJECT(
                'id', o.id,
                'total', o.total,
                'created_at', o.created_at
            )
        ) FILTER (WHERE o.id IS NOT NULL), 
        '[]'::json
    ) as orders
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE u.created_at > '2023-01-01'
GROUP BY u.id, u.name, u.email;

-- 2. Pagination optimization
-- Inefficient OFFSET/LIMIT for large datasets
SELECT id, name, email, created_at
FROM users
ORDER BY created_at DESC
OFFSET 100000 LIMIT 20;

-- Optimized cursor-based pagination
SELECT id, name, email, created_at
FROM users
WHERE created_at < '2023-06-15 10:30:00'
ORDER BY created_at DESC
LIMIT 20;

-- 3. Index optimization
-- Create composite indexes for common query patterns
CREATE INDEX CONCURRENTLY idx_users_status_created_at 
ON users (status, created_at DESC) 
WHERE status IN ('active', 'pending');

-- Partial index for frequently queried subset
CREATE INDEX CONCURRENTLY idx_orders_active_user_created 
ON orders (user_id, created_at DESC) 
WHERE status = 'active';

-- 4. Query rewriting for better performance
-- Inefficient EXISTS subquery
SELECT u.id, u.name
FROM users u
WHERE EXISTS (
    SELECT 1 FROM orders o 
    WHERE o.user_id = u.id AND o.status = 'completed'
);

-- Optimized with JOIN and DISTINCT
SELECT DISTINCT u.id, u.name
FROM users u
INNER JOIN orders o ON u.id = o.user_id
WHERE o.status = 'completed';

-- 5. Window functions for analytics
-- Calculate running totals and ranking efficiently
WITH monthly_sales AS (
    SELECT 
        DATE_TRUNC('month', created_at) as month,
        SUM(total) as monthly_total
    FROM orders
    WHERE created_at >= '2023-01-01'
    GROUP BY DATE_TRUNC('month', created_at)
)
SELECT 
    month,
    monthly_total,
    SUM(monthly_total) OVER (ORDER BY month) as running_total,
    LAG(monthly_total, 1) OVER (ORDER BY month) as previous_month,
    ROUND(
        100.0 * (monthly_total - LAG(monthly_total, 1) OVER (ORDER BY month)) / 
        LAG(monthly_total, 1) OVER (ORDER BY month), 
        2
    ) as growth_rate
FROM monthly_sales
ORDER BY month;
```

**Database Connection Pooling**:
```python
from sqlalchemy import create_engine, event
from sqlalchemy.pool import QueuePool
import time

class OptimizedConnectionPool:
    def __init__(self, database_url: str):
        # Connection pool configuration
        self.engine = create_engine(
            database_url,
            # Pool settings
            poolclass=QueuePool,
            pool_size=20,           # Number of connections to maintain
            max_overflow=40,        # Additional connections beyond pool_size
            pool_timeout=30,        # Seconds to wait for connection
            pool_recycle=3600,      # Recycle connections after 1 hour
            pool_pre_ping=True,     # Validate connections before use
            
            # Connection settings
            connect_args={
                "application_name": "web_app",
                "connect_timeout": 10,
                "command_timeout": 30,
            },
            
            # Execution settings
            echo=False,             # Set to True for SQL debugging
            future=True
        )
        
        # Connection pool event listeners
        self._setup_pool_events()
    
    def _setup_pool_events(self):
        """Setup connection pool monitoring events"""
        
        @event.listens_for(self.engine, "connect")
        def set_connection_settings(dbapi_connection, connection_record):
            """Configure new database connections"""
            with dbapi_connection.cursor() as cursor:
                # Set connection-level parameters
                cursor.execute("SET statement_timeout = '30s'")
                cursor.execute("SET lock_timeout = '10s'")
                cursor.execute("SET idle_in_transaction_session_timeout = '60s'")
                
                # Optimize for read-heavy workloads
                cursor.execute("SET default_transaction_isolation = 'read committed'")
                cursor.execute("SET synchronous_commit = 'off'")
        
        @event.listens_for(self.engine, "checkout")
        def receive_checkout(dbapi_connection, connection_record, connection_proxy):
            """Track connection checkout"""
            connection_record.info['checkout_time'] = time.time()
        
        @event.listens_for(self.engine, "checkin")
        def receive_checkin(dbapi_connection, connection_record):
            """Track connection checkin and monitor usage"""
            if 'checkout_time' in connection_record.info:
                duration = time.time() - connection_record.info['checkout_time']
                
                # Log long-running connections
                if duration > 10.0:
                    print(f"Long connection usage: {duration:.2f} seconds")
                
                del connection_record.info['checkout_time']
    
    def get_pool_status(self) -> dict:
        """Get connection pool status for monitoring"""
        pool = self.engine.pool
        
        return {
            "pool_size": pool.size(),
            "checked_in": pool.checkedin(),
            "checked_out": pool.checkedout(),
            "overflow": pool.overflow(),
            "invalid": pool.invalid(),
            "total_connections": pool.size() + pool.overflow()
        }

# Repository with optimized queries
class OptimizedUserRepository:
    def __init__(self, connection_pool: OptimizedConnectionPool):
        self.engine = connection_pool.engine
    
    def get_users_with_orders(self, limit: int = 20, cursor: str = None) -> dict:
        """Get users with their orders using cursor-based pagination"""
        
        # Base query with efficient JOIN
        base_query = """
        WITH user_orders AS (
            SELECT 
                u.id,
                u.name,
                u.email,
                u.created_at,
                JSON_AGG(
                    JSON_BUILD_OBJECT(
                        'id', o.id,
                        'total', o.total,
                        'status', o.status,
                        'created_at', o.created_at
                    ) ORDER BY o.created_at DESC
                ) FILTER (WHERE o.id IS NOT NULL) as orders
            FROM users u
            LEFT JOIN orders o ON u.id = o.user_id
            WHERE u.status = 'active'
            {cursor_condition}
            GROUP BY u.id, u.name, u.email, u.created_at
            ORDER BY u.created_at DESC
            LIMIT %(limit)s + 1
        )
        SELECT * FROM user_orders
        """
        
        params = {"limit": limit}
        cursor_condition = ""
        
        if cursor:
            cursor_condition = "AND u.created_at < %(cursor_time)s"
            params["cursor_time"] = cursor
        
        query = base_query.format(cursor_condition=cursor_condition)
        
        with self.engine.connect() as conn:
            result = conn.execute(text(query), params)
            rows = result.fetchall()
            
            # Check if there are more results
            has_more = len(rows) > limit
            if has_more:
                rows = rows[:-1]
            
            # Get next cursor
            next_cursor = rows[-1].created_at.isoformat() if rows and has_more else None
            
            return {
                "users": [dict(row._mapping) for row in rows],
                "has_more": has_more,
                "next_cursor": next_cursor
            }
    
    def bulk_insert_users(self, users_data: List[dict]) -> int:
        """Efficiently insert multiple users using bulk operations"""
        
        if not users_data:
            return 0
        
        # Use VALUES with multiple rows for efficient bulk insert
        values_template = "(" + ",".join(["%({}_{})s".format(col, i) 
                                        for col in ["id", "name", "email", "created_at"]
                                        for i in range(len(users_data))]) + ")"
        
        # Flatten parameters
        params = {}
        for i, user in enumerate(users_data):
            params[f"id_{i}"] = user["id"]
            params[f"name_{i}"] = user["name"]
            params[f"email_{i}"] = user["email"]
            params[f"created_at_{i}"] = user.get("created_at", "NOW()")
        
        # Build bulk insert query
        query = f"""
        INSERT INTO users (id, name, email, created_at)
        VALUES {','.join(['(%s,%s,%s,%s)' for _ in users_data])}
        ON CONFLICT (id) DO UPDATE SET
            name = EXCLUDED.name,
            email = EXCLUDED.email,
            updated_at = NOW()
        """
        
        # Flatten values for query
        values = []
        for user in users_data:
            values.extend([
                user["id"],
                user["name"], 
                user["email"],
                user.get("created_at", "NOW()")
            ])
        
        with self.engine.begin() as conn:
            result = conn.execute(text(query), values)
            return result.rowcount
```

### Application-Level Performance Optimization

**Async Processing and Task Queues**:
```python
import asyncio
import aioredis
from celery import Celery
from typing import List, Dict, Any
import json

# Celery configuration for background tasks
celery_app = Celery(
    'tasks',
    broker='redis://localhost:6379/0',
    backend='redis://localhost:6379/0'
)

celery_app.conf.update(
    task_serializer='json',
    accept_content=['json'],
    result_serializer='json',
    timezone='UTC',
    enable_utc=True,
    
    # Task routing
    task_routes={
        'tasks.send_email': {'queue': 'emails'},
        'tasks.generate_report': {'queue': 'reports'},
        'tasks.process_image': {'queue': 'media'},
    },
    
    # Worker configuration
    worker_prefetch_multiplier=4,
    task_acks_late=True,
    worker_max_tasks_per_child=1000,
    
    # Retry configuration
    task_default_retry_delay=60,
    task_max_retries=3,
)

@celery_app.task(bind=True, autoretry_for=(Exception,), retry_kwargs={'max_retries': 3})
def send_email_task(self, recipient: str, subject: str, body: str):
    """Background task for sending emails"""
    try:
        email_service = EmailService()
        email_service.send(recipient, subject, body)
        return {"status": "sent", "recipient": recipient}
    
    except Exception as exc:
        # Log error and retry
        print(f"Email sending failed: {exc}")
        raise self.retry(exc=exc, countdown=60)

@celery_app.task
def generate_user_report_task(user_id: str, report_type: str):
    """CPU-intensive task for generating reports"""
    report_generator = ReportGenerator()
    
    # Generate report (CPU-intensive operation)
    report_data = report_generator.generate(user_id, report_type)
    
    # Store result in cache for retrieval
    cache_key = f"report:{user_id}:{report_type}"
    redis_client.setex(cache_key, 3600, json.dumps(report_data))
    
    return {"report_id": cache_key, "status": "completed"}

# Async batch processing
class AsyncBatchProcessor:
    def __init__(self, batch_size: int = 100, max_concurrent: int = 10):
        self.batch_size = batch_size
        self.max_concurrent = max_concurrent
        self.semaphore = asyncio.Semaphore(max_concurrent)
    
    async def process_items_in_batches(self, items: List[Any], process_func):
        """Process items in batches with concurrency control"""
        
        # Split items into batches
        batches = [
            items[i:i + self.batch_size]
            for i in range(0, len(items), self.batch_size)
        ]
        
        async def process_batch(batch):
            async with self.semaphore:
                return await process_func(batch)
        
        # Process all batches concurrently
        results = await asyncio.gather(
            *[process_batch(batch) for batch in batches],
            return_exceptions=True
        )
        
        # Flatten results and handle errors
        processed_items = []
        errors = []
        
        for result in results:
            if isinstance(result, Exception):
                errors.append(result)
            else:
                processed_items.extend(result)
        
        return processed_items, errors

# Example: Bulk user processing
async def process_user_batch(user_ids: List[str]) -> List[dict]:
    """Process a batch of users"""
    async with aiohttp.ClientSession() as session:
        tasks = []
        
        for user_id in user_ids:
            task = asyncio.create_task(
                enrich_user_data(session, user_id)
            )
            tasks.append(task)
        
        results = await asyncio.gather(*tasks, return_exceptions=True)
        
        # Filter out errors and return successful results
        return [result for result in results if not isinstance(result, Exception)]

async def enrich_user_data(session: aiohttp.ClientSession, user_id: str) -> dict:
    """Enrich user data from multiple sources"""
    
    # Fetch data from multiple services concurrently
    tasks = [
        fetch_user_profile(session, user_id),
        fetch_user_preferences(session, user_id),
        fetch_user_activity(session, user_id)
    ]
    
    profile, preferences, activity = await asyncio.gather(*tasks)
    
    return {
        "user_id": user_id,
        "profile": profile,
        "preferences": preferences,
        "activity": activity,
        "enriched_at": time.time()
    }

# Usage example
async def bulk_process_users(user_ids: List[str]):
    """Process large number of users efficiently"""
    
    processor = AsyncBatchProcessor(batch_size=50, max_concurrent=5)
    
    processed_users, errors = await processor.process_items_in_batches(
        user_ids,
        process_user_batch
    )
    
    if errors:
        print(f"Processing errors: {len(errors)}")
        for error in errors:
            print(f"Error: {error}")
    
    print(f"Successfully processed {len(processed_users)} users")
    return processed_users
```

**Memory Optimization and Streaming**:
```python
import asyncio
import asyncpg
from typing import AsyncIterator, Dict, Any
import json
import gzip
from io import StringIO

class StreamingDataProcessor:
    """Process large datasets without loading everything into memory"""
    
    def __init__(self, db_pool: asyncpg.Pool):
        self.db_pool = db_pool
    
    async def stream_users(self, batch_size: int = 1000) -> AsyncIterator[List[Dict[str, Any]]]:
        """Stream users from database in batches"""
        
        async with self.db_pool.acquire() as conn:
            # Use server-side cursor for memory efficiency
            async with conn.transaction():
                async for batch in conn.cursor(
                    "SELECT id, name, email, created_at FROM users ORDER BY id",
                    prefetch=batch_size
                ).batched(batch_size):
                    
                    yield [dict(row) for row in batch]
    
    async def export_users_to_json_stream(self, output_file: str):
        """Export users to compressed JSON file without loading all data"""
        
        with gzip.open(output_file, 'wt', encoding='utf-8') as f:
            f.write('{"users": [\n')
            
            first_batch = True
            total_users = 0
            
            async for user_batch in self.stream_users():
                if not first_batch:
                    f.write(',\n')
                
                # Write batch to file
                batch_json = json.dumps(user_batch, indent=2, default=str)
                
                # Remove outer array brackets and add to stream
                batch_content = batch_json[1:-1]  # Remove [ ]
                f.write(batch_content)
                
                total_users += len(user_batch)
                first_batch = False
                
                # Optional: yield control to event loop
                await asyncio.sleep(0)
            
            f.write('\n]}')
            
        return total_users
    
    async def process_large_dataset(self, process_func):
        """Process large dataset with memory-efficient streaming"""
        
        total_processed = 0
        
        async for batch in self.stream_users():
            # Process batch
            try:
                await process_func(batch)
                total_processed += len(batch)
                
                # Log progress
                if total_processed % 10000 == 0:
                    print(f"Processed {total_processed} users")
                    
            except Exception as e:
                print(f"Error processing batch: {e}")
                continue
        
        return total_processed

# Memory-efficient data structures
class LRUCache:
    """Memory-efficient LRU cache implementation"""
    
    def __init__(self, max_size: int = 10000):
        self.max_size = max_size
        self.cache = {}
        self.access_order = []
    
    def get(self, key: str) -> Any:
        if key in self.cache:
            # Move to end (most recently used)
            self.access_order.remove(key)
            self.access_order.append(key)
            return self.cache[key]
        return None
    
    def put(self, key: str, value: Any):
        if key in self.cache:
            # Update existing key
            self.cache[key] = value
            self.access_order.remove(key)
            self.access_order.append(key)
        else:
            # Add new key
            if len(self.cache) >= self.max_size:
                # Remove least recently used
                lru_key = self.access_order.pop(0)
                del self.cache[lru_key]
            
            self.cache[key] = value
            self.access_order.append(key)
    
    def size(self) -> int:
        return len(self.cache)
    
    def clear(self):
        self.cache.clear()
        self.access_order.clear()

# Generator-based data processing
def process_csv_file_memory_efficient(file_path: str, chunk_size: int = 8192):
    """Process large CSV files without loading into memory"""
    
    import csv
    
    with open(file_path, 'r', encoding='utf-8') as file:
        # Read file in chunks to avoid memory issues
        reader = csv.DictReader(file)
        
        batch = []
        for row in reader:
            batch.append(row)
            
            if len(batch) >= chunk_size:
                yield batch
                batch = []
        
        # Yield remaining items
        if batch:
            yield batch

# Usage example
async def efficient_user_migration():
    """Migrate users efficiently with streaming"""
    
    db_pool = await asyncpg.create_pool(
        "postgresql://user:pass@localhost/db",
        min_size=5,
        max_size=20
    )
    
    processor = StreamingDataProcessor(db_pool)
    
    # Process users in streaming fashion
    async def migrate_user_batch(users: List[Dict]):
        # Perform migration logic for batch
        for user in users:
            # Transform and migrate user data
            await migrate_single_user(user)
    
    total_migrated = await processor.process_large_dataset(migrate_user_batch)
    print(f"Migrated {total_migrated} users")
    
    await db_pool.close()
```

---

## Real-World Case Studies

### Netflix: Global Video Streaming Platform

**Architecture Overview**:
```
┌─────────────────────────────────────────────────────────────────┐
│                        Netflix Architecture                     │
├─────────────────────────────────────────────────────────────────┤
│  CDN (Open Connect)                                             │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐              │
│  │ Edge    │ │ Edge    │ │ Edge    │ │ Edge    │              │
│  │ Server  │ │ Server  │ │ Server  │ │ Server  │              │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘              │
├─────────────────────────────────────────────────────────────────┤
│  AWS Cloud Infrastructure                                       │
│  ┌────────────────┐ ┌────────────────┐ ┌────────────────┐      │
│  │ API Gateway    │ │ User Service   │ │ Recommendation │      │
│  │ (Zuul)         │ │ (Microservice) │ │ Service        │      │
│  └────────────────┘ └────────────────┘ └────────────────┘      │
│                                                                 │
│  ┌────────────────┐ ┌────────────────┐ ┌────────────────┐      │
│  │ Video Metadata │ │ Billing        │ │ Analytics      │      │
│  │ Service        │ │ Service        │ │ Service        │      │
│  └────────────────┘ └────────────────┘ └────────────────┘      │
├─────────────────────────────────────────────────────────────────┤
│  Data Layer                                                     │
│  ┌────────────┐ ┌────────────┐ ┌─────────────┐                │
│  │ Cassandra  │ │ ElasticSear│ │ S3 Storage  │                │
│  │ (Metadata) │ │ (Logs)     │ │ (Videos)    │                │
│  └────────────┘ └────────────┘ └─────────────┘                │
└─────────────────────────────────────────────────────────────────┘
```

**Key Design Decisions**:
- **Microservices**: 1000+ microservices for different business domains
- **Cassandra**: NoSQL for high write throughput (viewing history, ratings)
- **Hystrix**: Circuit breakers for resilience
- **Zuul**: API gateway for routing and filtering
- **Open Connect CDN**: 95% of traffic served from edge locations

**Scaling Numbers**:
- 230M+ global subscribers
- 15,000+ titles in catalog
- 1B+ hours watched daily
- 200+ AWS regions
- 99.99% availability SLA

### Uber: Global Ride-Sharing Platform

**Microservices Architecture**:
```python
# Uber's service decomposition example
class RideRequestService:
    """Handles ride requests and matching"""
    
    def __init__(self):
        self.location_service = LocationService()
        self.driver_service = DriverService()
        self.pricing_service = PricingService()
        self.dispatch_service = DispatchService()
    
    async def request_ride(self, user_id: str, pickup_location: dict, destination: dict):
        # Get real-time driver locations
        nearby_drivers = await self.location_service.find_nearby_drivers(
            pickup_location, radius=2000  # 2km radius
        )
        
        # Filter available drivers
        available_drivers = await self.driver_service.filter_available(nearby_drivers)
        
        # Calculate pricing
        estimated_price = await self.pricing_service.calculate_price(
            pickup_location, destination, demand_multiplier=1.2
        )
        
        # Create ride request
        ride_request = RideRequest(
            user_id=user_id,
            pickup_location=pickup_location,
            destination=destination,
            estimated_price=estimated_price,
            status="requested"
        )
        
        # Dispatch to best driver using optimization algorithm
        assigned_driver = await self.dispatch_service.assign_driver(
            ride_request, available_drivers
        )
        
        if assigned_driver:
            ride_request.driver_id = assigned_driver.id
            ride_request.status = "driver_assigned"
            
            # Publish events for real-time updates
            await self.event_bus.publish(RideRequestAcceptedEvent(ride_request))
        
        return ride_request

# Real-time location tracking with geohashing
class LocationService:
    def __init__(self, redis_cluster):
        self.redis = redis_cluster
        self.geohash_precision = 7  # ~150m precision
    
    async def update_driver_location(self, driver_id: str, lat: float, lon: float):
        """Update driver location with geospatial indexing"""
        
        # Store in Redis with geospatial commands
        await self.redis.geoadd(
            "driver_locations",
            lon, lat, driver_id
        )
        
        # Set expiration for inactive drivers
        await self.redis.expire("driver_locations", 300)  # 5 minutes
        
        # Publish location update for real-time tracking
        await self.redis.publish(
            f"driver_location:{driver_id}",
            json.dumps({"lat": lat, "lon": lon, "timestamp": time.time()})
        )
    
    async def find_nearby_drivers(self, location: dict, radius: int) -> List[dict]:
        """Find drivers within radius using Redis geospatial queries"""
        
        nearby = await self.redis.georadius(
            "driver_locations",
            location["lon"], location["lat"],
            radius, "m",
            withcoord=True, withdist=True,
            sort="ASC", count=50  # Limit to 50 closest drivers
        )
        
        drivers = []
        for driver_data in nearby:
            driver_id, distance, coordinates = driver_data
            drivers.append({
                "id": driver_id,
                "distance": float(distance),
                "lat": float(coordinates[1]),
                "lon": float(coordinates[0])
            })
        
        return drivers

# Dynamic pricing with machine learning
class PricingService:
    def __init__(self):
        self.ml_model = load_pricing_model()
        self.base_rates = {
            "uberx": 1.0,
            "uber_comfort": 1.3,
            "uber_black": 2.0
        }
    
    async def calculate_price(self, pickup: dict, destination: dict, 
                            ride_type: str = "uberx", **kwargs) -> dict:
        """Calculate dynamic pricing based on multiple factors"""
        
        # Calculate base fare
        distance = await self.calculate_distance(pickup, destination)
        estimated_time = await self.calculate_eta(pickup, destination)
        
        base_fare = self.base_rates[ride_type] * distance
        time_fare = estimated_time * 0.2  # $0.20 per minute
        
        # Get demand multiplier using ML model
        features = {
            "pickup_lat": pickup["lat"],
            "pickup_lon": pickup["lon"],
            "hour_of_day": datetime.now().hour,
            "day_of_week": datetime.now().weekday(),
            "weather_condition": await self.get_weather(pickup),
            "nearby_drivers": len(kwargs.get("available_drivers", [])),
            "recent_ride_requests": await self.get_recent_demand(pickup)
        }
        
        demand_multiplier = self.ml_model.predict([list(features.values())])[0]
        demand_multiplier = max(1.0, min(3.0, demand_multiplier))  # Cap between 1x-3x
        
        # Calculate final price
        subtotal = (base_fare + time_fare) * demand_multiplier
        booking_fee = 2.50
        total = subtotal + booking_fee
        
        return {
            "base_fare": round(base_fare, 2),
            "time_fare": round(time_fare, 2),
            "demand_multiplier": round(demand_multiplier, 2),
            "subtotal": round(subtotal, 2),
            "booking_fee": booking_fee,
            "total": round(total, 2),
            "estimated_distance": distance,
            "estimated_time": estimated_time
        }
```

**Uber's Scaling Challenges & Solutions**:
- **Challenge**: Real-time location tracking for millions of drivers
- **Solution**: Redis geospatial indexing + Kafka for event streaming
- **Challenge**: Dynamic pricing at global scale  
- **Solution**: Machine learning models + distributed caching
- **Challenge**: Handling peak demand (5x normal load during events)
- **Solution**: Auto-scaling + surge pricing + driver incentives

### Amazon: E-commerce Platform

**Service-Oriented Architecture**:
```yaml
# Amazon's service decomposition (simplified)
services:
  product-catalog:
    responsibilities:
      - Product information management
      - Search and browse functionality
      - Inventory levels
    data_stores:
      - DynamoDB (product metadata)
      - Elasticsearch (search index)
      - S3 (product images)
    
  shopping-cart:
    responsibilities:
      - Cart management
      - Session handling
      - Price calculations
    data_stores:
      - DynamoDB (cart data)
      - ElastiCache (session data)
    
  order-management:
    responsibilities:
      - Order processing
      - Payment handling
      - Fulfillment coordination
    data_stores:
      - RDS (order data)
      - SQS (order processing queues)
    
  recommendation-engine:
    responsibilities:
      - Personalized recommendations
      - Collaborative filtering
      - A/B testing
    data_stores:
      - EMR (batch processing)
      - Kinesis (real-time data)
      - ML models on SageMaker
```

**Amazon's Architecture Patterns**:
```python
# Event-driven architecture for order processing
class OrderEventHandler:
    def __init__(self):
        self.inventory_service = InventoryService()
        self.payment_service = PaymentService()
        self.fulfillment_service = FulfillmentService()
        self.notification_service = NotificationService()
    
    async def handle_order_placed(self, event: OrderPlacedEvent):
        """Handle order placement with distributed saga"""
        
        order_id = event.order_id
        
        try:
            # Step 1: Reserve inventory
            reservation = await self.inventory_service.reserve_items(
                order_id, event.items
            )
            
            # Step 2: Process payment
            payment = await self.payment_service.charge_payment(
                event.customer_id, event.total_amount, order_id
            )
            
            # Step 3: Create fulfillment request
            fulfillment = await self.fulfillment_service.create_fulfillment(
                order_id, event.items, event.shipping_address
            )
            
            # Step 4: Update order status
            await self.update_order_status(order_id, "confirmed")
            
            # Step 5: Send confirmation
            await self.notification_service.send_order_confirmation(
                event.customer_id, order_id
            )
            
        except InventoryError:
            # Compensating action: cancel order
            await self.handle_inventory_unavailable(order_id, event)
            
        except PaymentError:
            # Compensating actions: release inventory, cancel order
            await self.inventory_service.release_reservation(reservation.id)
            await self.handle_payment_failed(order_id, event)
            
        except FulfillmentError:
            # Compensating actions: refund payment, release inventory
            await self.payment_service.refund_payment(payment.id)
            await self.inventory_service.release_reservation(reservation.id)
            await self.handle_fulfillment_failed(order_id, event)

# Recommendation engine with ML
class PersonalizedRecommendationEngine:
    def __init__(self):
        self.user_behavior_service = UserBehaviorService()
        self.product_similarity_service = ProductSimilarityService()
        self.ml_model_service = MLModelService()
    
    async def get_recommendations(self, user_id: str, context: dict) -> List[dict]:
        """Generate personalized product recommendations"""
        
        # Get user's behavior history
        user_history = await self.user_behavior_service.get_user_history(user_id)
        
        # Get user preferences and demographics
        user_profile = await self.user_behavior_service.get_user_profile(user_id)
        
        # Collaborative filtering: find similar users
        similar_users = await self.find_similar_users(user_id, user_history)
        
        # Content-based filtering: find similar products
        viewed_products = [item["product_id"] for item in user_history["views"]]
        similar_products = await self.product_similarity_service.find_similar_products(
            viewed_products
        )
        
        # ML model predictions
        ml_recommendations = await self.ml_model_service.predict_user_preferences(
            user_id, context
        )
        
        # Combine and rank recommendations
        all_recommendations = self.combine_recommendations([
            similar_users,
            similar_products, 
            ml_recommendations
        ])
        
        # Apply business rules and filters
        filtered_recommendations = await self.apply_business_filters(
            all_recommendations, user_profile, context
        )
        
        # Return top N recommendations
        return filtered_recommendations[:20]
    
    async def apply_business_filters(self, recommendations: List[dict], 
                                   user_profile: dict, context: dict) -> List[dict]:
        """Apply business rules to recommendations"""
        
        filtered = []
        
        for rec in recommendations:
            product = rec["product"]
            
            # Filter out of stock items
            if not product.get("in_stock"):
                continue
            
            # Filter by user's price range
            max_price = user_profile.get("max_price_preference", 10000)
            if product["price"] > max_price:
                continue
            
            # Filter adult content based on user preferences
            if product.get("adult_content") and not user_profile.get("allow_adult_content"):
                continue
            
            # Boost trending products
            if product.get("is_trending"):
                rec["score"] *= 1.2
            
            # Boost products with high ratings
            if product.get("rating", 0) >= 4.5:
                rec["score"] *= 1.1
            
            filtered.append(rec)
        
        # Sort by final score
        return sorted(filtered, key=lambda x: x["score"], reverse=True)
```

**Amazon's Scale Numbers**:
- **Orders**: 1.6 billion orders annually
- **Products**: 350+ million products in catalog
- **Traffic**: 2+ billion unique visitors monthly
- **Infrastructure**: 25+ AWS regions, 80+ availability zones
- **Services**: 1000+ microservices

---

*Comprehensive system design guide covering scalability patterns, real-world architectures, and performance optimization strategies used by leading tech companies. Based on production systems handling millions of users and requests.*