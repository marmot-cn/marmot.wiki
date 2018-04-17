# HelloWorld

---

### 下载代码

```
git clone https://github.com/chloroplast1983/marmot
```

### 启动环境

```
docker-compose up -d
```

### 更新扩展包

```
./smart composer
```

或者

```
docker exec -it marmot-phpfpm composer install
```

### 访问网站

```
curl 127.0.0.1 会输出 Hello World marmot 
```