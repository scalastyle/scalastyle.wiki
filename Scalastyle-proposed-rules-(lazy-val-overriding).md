## Purpose

Avoid null during initialization of overriding val: see https://github.com/paulp/scala-faq/wiki/Initialization-Order

## Pattern

override val (with no 'lazy') or override def when abstract definition is a val and we are not in an early initialization block.

## Configuration

* EarlyInit
* LazyVal
* both