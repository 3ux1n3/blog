# [{{ site.Title }}]({{ site.BaseURL }})

{{ site.Params.subtitle }}

{{ range (where site.RegularPages "Section" "posts").GroupByDate "2006" -}}
## {{ .Key }}
{{ range .Pages }}
- `{{ .Date.Format "Jan 02" }}` [{{ .Title }}](content/{{ .File.Path }}){{ with .Description }} — {{ . }}{{ end }}
{{ end }}
{{ end -}}
[RSS]({{ site.BaseURL }}index.xml)
