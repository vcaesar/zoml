[English](../README.md) | 简体中文 | [繁體中文](README.zht.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Español](README.es.md) | [Русский](README.ru.md) | [Português](README.pt.md)

# zoml

ZOML：Zoml's Obvious, Minimal Language（Zoml 的直观、极简语言），一个更好的 TOML。

## 目标

ZOML 保留了 TOML 成为优秀配置格式的特质：直观的语义、顶层为哈希表，以及 TOML v1.1.0 的字符串、数字、布尔值和一等公民的日期时间。它补充了大型 TOML 文件所缺失的能力：

## 示例

```zoml
# This is a ZOML document.

title1 = "ZOML Example"
version: "1.0"                    // `key: value` is `key = value`

owner {                           /* a block is a table */
  title = title1                   # a bare name refers to an earlier key
  name = "Tom Preston-Werner"
  dob = 1979-05-27T07:32:00-08:00 # First class dates
}

database {
  server = "192.168.1.1"
  ports = [8000, 8001, 8002]
  connection_max = 5000
  enabled = true
}

servers {
  # Indentation (tabs and/or spaces) is allowed but not required
  alpha { ip = "10.0.0.1", dc = "eqdc10" }
  beta  { ip = "10.0.0.2", dc = "eqdc10" }
}

rollover {
  max_size = "50gb"
  max_age = "30d"
}
servers.hot = rollover            // dotted keys extend a table; this copies rollover
servers.hot.max_files = 10        // and extends only the copy

clients {
  data = [["gamma", "delta"], [1, 2]]
  url = "test.com"
}

# Line breaks are OK when inside arrays
hosts = [
  "alpha",
  "omega",
]

fruits = [{ name = "apple", type = "fruit" }, { name = "pear" }]
```

## Go

```
go get github.com/vcaesar/zoml       # Zoml golang version
```

```go
package main

import (
	"errors"
	"fmt"
	"log"

	"github.com/vcaesar/zoml"
)

const src = `
title1 = "ZOML Example"

owner {
  title = title1                 // a bare name refers to an earlier key
  name = "Tom Preston-Werner"
  dob = 1979-05-27T07:32:00-08:00
}

fruits = [{ name = "apple" }, { name = "pear" }]   // an array of tables, inline

database {
  ports = [8000, 8001, 8002]
  enabled = true
}
`

type Config struct {
	Title string `zoml:"title1"`
	Owner struct {
		Name string
		Dob  zoml.Datetime
	}
	Database struct {
		Ports   []int
		Enabled bool
	}
	Fruits []struct{ Name string }
}

func main() {
	var cfg Config
	if err := zoml.Unmarshal([]byte(src), &cfg); err != nil {
		log.Fatal(err)
	}
	fmt.Println(cfg.Owner.Name, cfg.Owner.Dob, cfg.Database.Ports, cfg.Fruits[0].Name)

	doc, err := zoml.Parse([]byte(src)) // a *zoml.Table, keys in order
	if err != nil {
		log.Fatal(err)
	}
	v, _ := doc.Lookup("owner.title")
	fmt.Println(v)

	out, err := zoml.Marshal(cfg)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Print(string(out))

	_, err = zoml.Parse([]byte("a = 1\nb = nope"))
	fmt.Println(err, errors.Is(err, zoml.ErrUndefinedReference))
}
```

输出：

```
Tom Preston-Werner 1979-05-27T07:32:00-08:00 [8000 8001 8002] apple
ZOML Example
title1 = "ZOML Example"
Owner {
  Name = "Tom Preston-Werner"
  Dob = 1979-05-27T07:32:00-08:00
}
Database {
  Ports = [8000, 8001, 8002]
  Enabled = true
}
Fruits = [{ Name = "apple" }, { Name = "pear" }]
2:5: undefined reference 'nope' true
```

## 许可证

[Apache License 2.0](../LICENSE)。
