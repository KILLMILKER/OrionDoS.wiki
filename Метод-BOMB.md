# Установка

***
Взято с `github.com/mariotrucco/bombardier/tree/78-add-proxy-support`

1. Загрузите и установите Golang [go.dev/dl/#stable](https://go.dev/dl/#stable)
1. Запустите в bash/PowerShell:

```PowerShell
mkdir bombardier_tmp

cd bombardier_tmp

go mod init bombardier_tmp

go mod edit -replace github.com/codesenberg/bombardier=github.com/PXEiYyMH8F/bombardier@78-add-proxy-support

go get github.com/codesenberg/bombardier

cd ..

rm -r bombardier_tmp
```

1. Расположение исполняемого файла: `$GOPATH/bin/bombardier` (Linux) или `%GOPATH%\bin\bombardier.exe` (Windows)