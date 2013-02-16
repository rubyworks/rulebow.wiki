# Package Manifest Recipes

##  Direct Approach

```ruby
manifest = %w[bin/**/* lib/**/* *.md]

state :need_manifest? do
  files = manifest.map{ |d| Dir[d] }.flatten
  saved = File.readlines('MANIFEST').map{ |f| f.strip }
  files != saved
end

desc "update manifest"
rule need_manifest? do
  files = manifest.map{ |d| Dir[d] }.flatten
  File.open('MANIFEST', 'w'){ |f| f << files.join("\n") }
end
```

## Using Mast Tool

The [mast](http://github.com/rubyworks/mast) tool is helpful little
utility specifically designed for creating file manifests.

```ruby
state :need_manifest? do
  sh "mast --quiet --verify"
end

desc "update manifest"
rule need_manifest? do
  sh "mast -u"
end
```
