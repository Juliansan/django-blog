# Django QuerySet Cheatsheet

## 📑 Table of Contents

1. [Creating/Inserting Records](#creating-inserting-records)
2. [Selecting/Retrieving Records](#selecting-retrieving-records)
3. [Filtering Records](#filtering-records)
4. [Complex Queries with Q Objects](#complex-queries-with-q-objects)
5. [Updating Records](#updating-records)
6. [Deleting Records](#deleting-records)
7. [Aggregation & Annotation](#aggregation--annotation)
8. [Ordering & Limiting](#ordering--limiting)
9. [Relationships & Joins](#relationships--joins)
10. [Performance Optimization](#performance-optimization)
11. [Exists & Count](#exists--count)
12. [Date & Time Queries](#date--time-queries)
13. [Raw SQL & Custom Queries](#raw-sql--custom-queries)
14. [Transactions](#transactions)
15. [Common Patterns & Best Practices](#common-patterns--best-practices)

---

## Creating/Inserting Records

### Basic Creation
```python
# Method 1: Create and save
post = Post(title="My Post", content="Content here")
post.save()

# Method 2: Create in one step
post = Post.objects.create(
    title="My Post",
    content="Content here",
    author=user
)

# Method 3: Get or create (avoid duplicates)
post, created = Post.objects.get_or_create(
    slug="my-post",
    defaults={
        'title': "My Post",
        'content': "Content here",
        'author': user
    }
)
# created is True if new, False if existed

# Method 4: Update or create
post, created = Post.objects.update_or_create(
    slug="my-post",
    defaults={
        'title': "Updated Title",
        'content': "Updated content"
    }
)
```

### Bulk Creation
```python
# Create multiple records efficiently
posts = [
    Post(title=f"Post {i}", content=f"Content {i}", author=user)
    for i in range(100)
]
Post.objects.bulk_create(posts)

# With ignore_conflicts (PostgreSQL, SQLite 3.24+)
Post.objects.bulk_create(posts, ignore_conflicts=True)

# With update_conflicts (PostgreSQL, SQLite 3.24+)
Post.objects.bulk_create(
    posts,
    update_conflicts=True,
    update_fields=['content', 'updated'],
    unique_fields=['slug']
)
```

---

## Selecting/Retrieving Records

### Get Single Record
```python
# Get by primary key
post = Post.objects.get(pk=1)
post = Post.objects.get(id=1)

# Get by unique field
post = Post.objects.get(slug="my-post")

# Get with multiple conditions
post = Post.objects.get(slug="my-post", status="PB")

# Raises DoesNotExist if not found
# Raises MultipleObjectsReturned if multiple found
```

### Get Multiple Records
```python
# Get all records
all_posts = Post.objects.all()

# First/Last
first_post = Post.objects.first()
last_post = Post.objects.last()

# Get specific record by index (requires ordering)
third_post = Post.objects.all()[2]

# Latest/Earliest (by date field)
latest = Post.objects.latest('created')
earliest = Post.objects.earliest('created')
```

### Safe Retrieval
```python
# Get or None (doesn't raise exception)
from django.shortcuts import get_object_or_404

post = Post.objects.filter(slug="my-post").first()  # Returns None if not found

# Get or 404 (for views)
post = get_object_or_404(Post, slug="my-post")
post = get_object_or_404(Post, slug="my-post", status="PB")
```

---

## Filtering Records

### Basic Filters
```python
# Exact match
Post.objects.filter(status="PB")
Post.objects.filter(status__exact="PB")

# Not equal (exclude)
Post.objects.exclude(status="DF")

# Multiple conditions (AND)
Post.objects.filter(status="PB", author=user)

# Chain filters (AND)
Post.objects.filter(status="PB").filter(author=user)
```

### Comparison Operators
```python
# Greater than
Post.objects.filter(id__gt=10)

# Greater than or equal
Post.objects.filter(id__gte=10)

# Less than
Post.objects.filter(id__lt=100)

# Less than or equal
Post.objects.filter(id__lte=100)

# In a list
Post.objects.filter(id__in=[1, 2, 3, 4, 5])
Post.objects.filter(status__in=["PB", "DF"])

# Range (inclusive)
Post.objects.filter(id__range=(10, 20))
```

### String Matching
```python
# Contains (case-sensitive)
Post.objects.filter(title__contains="Django")

# Case-insensitive contains
Post.objects.filter(title__icontains="django")

# Starts with
Post.objects.filter(title__startswith="How to")
Post.objects.filter(title__istartswith="how to")  # Case-insensitive

# Ends with
Post.objects.filter(title__endswith="Guide")
Post.objects.filter(title__iendswith="guide")  # Case-insensitive

# Exact match (case-insensitive)
Post.objects.filter(slug__iexact="my-post")

# Regular expression
Post.objects.filter(title__regex=r'^(An?|The) +')
Post.objects.filter(title__iregex=r'^(an?|the) +')  # Case-insensitive
```

### Null/Empty Checks
```python
# Is null
Post.objects.filter(publish__isnull=True)
Post.objects.filter(publish__isnull=False)

# Empty string
Post.objects.filter(title__exact='')
Post.objects.filter(title='')

# Not empty
Post.objects.exclude(title='')
```

---

## Complex Queries with Q Objects

### OR Queries
```python
from django.db.models import Q

# OR condition
Post.objects.filter(Q(status="PB") | Q(status="DF"))

# Complex OR with AND
Post.objects.filter(
    Q(status="PB") | Q(status="DF"),
    author=user
)

# Multiple OR conditions
Post.objects.filter(
    Q(title__icontains="django") | 
    Q(content__icontains="django") |
    Q(title__icontains="python")
)
```

### NOT Queries
```python
# NOT condition
Post.objects.filter(~Q(status="DF"))

# Complex NOT
Post.objects.filter(~Q(status="DF") & ~Q(author=user))
```

### Combined Logic
```python
# (A OR B) AND C
Post.objects.filter(
    (Q(title__icontains="django") | Q(content__icontains="django")) &
    Q(status="PB")
)

# A OR (B AND C)
Post.objects.filter(
    Q(status="PB") | (Q(created__year=2024) & Q(author=user))
)

# NOT (A OR B)
Post.objects.filter(~(Q(status="DF") | Q(author__isnull=True)))
```

---

## Updating Records

### Update Single Record
```python
# Get and update
post = Post.objects.get(id=1)
post.title = "Updated Title"
post.save()

# Update specific fields only (more efficient)
post.title = "Updated Title"
post.save(update_fields=['title'])
```

### Update Multiple Records
```python
# Update all matching records
Post.objects.filter(status="DF").update(status="PB")

# Update with multiple fields
Post.objects.filter(author=user).update(
    status="PB",
    publish=timezone.now()
)

# Update all records
Post.objects.all().update(status="PB")
```

### Update with F Objects (Field References)
```python
from django.db.models import F

# Increment/decrement
Post.objects.filter(id=1).update(views=F('views') + 1)

# Copy from another field
Post.objects.all().update(summary=F('content'))

# Math operations
Post.objects.all().update(
    discounted_price=F('price') * 0.9
)

# String concatenation (PostgreSQL)
from django.db.models.functions import Concat
from django.db.models import Value

Post.objects.update(
    title=Concat(Value('Draft: '), F('title'))
)
```

### Conditional Updates
```python
from django.db.models import Case, When, Value

# Update based on conditions
Post.objects.update(
    status=Case(
        When(publish__lte=timezone.now(), then=Value('PB')),
        When(publish__gt=timezone.now(), then=Value('DF')),
        default=Value('DF')
    )
)
```

### Bulk Update
```python
# Update multiple records efficiently
posts = Post.objects.filter(author=user)
for post in posts:
    post.status = "PB"

# Bulk update (more efficient)
Post.objects.bulk_update(posts, ['status'])

# With specific batch size
Post.objects.bulk_update(posts, ['status', 'updated'], batch_size=100)
```

---

## Deleting Records

### Delete Single Record
```python
# Get and delete
post = Post.objects.get(id=1)
post.delete()

# Returns (number_deleted, {model: count})
# Example: (1, {'blog.Post': 1})
```

### Delete Multiple Records
```python
# Delete with filter
Post.objects.filter(status="DF").delete()

# Delete all (BE CAREFUL!)
Post.objects.all().delete()

# Delete with complex conditions
Post.objects.filter(
    created__lt=timezone.now() - timedelta(days=365)
).delete()
```

### Delete with Q Objects
```python
# Delete with OR conditions
Post.objects.filter(
    Q(status="DF") | Q(publish__isnull=True)
).delete()

# Delete with NOT
Post.objects.filter(~Q(author=user)).delete()
```

### Cascade Behavior
```python
# On delete behavior is defined in the model ForeignKey
# on_delete=models.CASCADE - Delete related objects
# on_delete=models.PROTECT - Prevent deletion
# on_delete=models.SET_NULL - Set FK to NULL
# on_delete=models.SET_DEFAULT - Set to default value
# on_delete=models.DO_NOTHING - Do nothing (can cause DB errors)

# Example: Deleting user will delete all their posts if on_delete=CASCADE
user.delete()  # All user's posts are also deleted
```

---

## Aggregation & Annotation

### Aggregate (Summary over QuerySet)
```python
from django.db.models import Count, Sum, Avg, Max, Min

# Count all posts
total = Post.objects.count()
total = Post.objects.aggregate(total=Count('id'))  # {'total': 100}

# Multiple aggregations
stats = Post.objects.aggregate(
    total=Count('id'),
    published=Count('id', filter=Q(status='PB')),
    avg_views=Avg('views'),
    max_views=Max('views')
)
# {'total': 100, 'published': 75, 'avg_views': 150.5, 'max_views': 1000}

# With filter
published_count = Post.objects.filter(status='PB').aggregate(Count('id'))
```

### Annotate (Add Computed Fields)
```python
from django.db.models import Count, Sum, Avg

# Add post count to each author
authors = User.objects.annotate(post_count=Count('blog_posts'))
for author in authors:
    print(f"{author.username}: {author.post_count} posts")

# Add average rating
posts = Post.objects.annotate(avg_rating=Avg('comments__rating'))

# Multiple annotations
posts = Post.objects.annotate(
    comment_count=Count('comments'),
    avg_rating=Avg('comments__rating'),
    total_likes=Count('likes')
)

# Conditional annotation
from django.db.models import Case, When, IntegerField

posts = Post.objects.annotate(
    published_count=Count(
        Case(When(status='PB', then=1), output_field=IntegerField())
    )
)

# Filter by annotation
popular_authors = User.objects.annotate(
    post_count=Count('blog_posts')
).filter(post_count__gte=10)
```

---

## Ordering & Limiting

### Ordering
```python
# Order by field (ascending)
Post.objects.order_by('created')

# Order by field (descending)
Post.objects.order_by('-created')

# Multiple fields
Post.objects.order_by('-status', 'created')

# Order by related field
Post.objects.order_by('author__username')

# Random order
Post.objects.order_by('?')

# Clear existing ordering
Post.objects.order_by()  # Remove default ordering from Meta

# Order by annotation
posts = Post.objects.annotate(
    comment_count=Count('comments')
).order_by('-comment_count')
```

### Limiting Results
```python
# First 5 records
Post.objects.all()[:5]

# Records 5-10 (offset 5, limit 5)
Post.objects.all()[5:10]

# Last record (requires ordering)
Post.objects.order_by('-created')[:1]

# Get one record (returns object, not queryset)
Post.objects.first()
Post.objects.last()

# Get exact index (requires ordering)
Post.objects.order_by('created')[10]  # 11th record
```

### Distinct
```python
# Remove duplicates
Post.objects.values('author').distinct()

# Distinct on specific fields (PostgreSQL only)
Post.objects.distinct('author', 'status')

# Distinct with order_by (must match on PostgreSQL)
Post.objects.order_by('author').distinct('author')
```

---

## Relationships & Joins

### Forward Relations (ForeignKey)
```python
# Access related object
post = Post.objects.get(id=1)
author = post.author  # Triggers DB query

# Filter by related field
Post.objects.filter(author__username="john")
Post.objects.filter(author__email__endswith="@example.com")

# Chaining through multiple relations
Comment.objects.filter(post__author__username="john")
```

### Reverse Relations
```python
# Access reverse relation (related_name)
user = User.objects.get(username="john")
posts = user.blog_posts.all()  # related_name="blog_posts"

# Without related_name, use model_set
# user.post_set.all()

# Filter by reverse relation
User.objects.filter(blog_posts__status="PB")

# Count reverse relations
User.objects.annotate(post_count=Count('blog_posts'))
```

### Select Related (JOIN for ForeignKey/OneToOne)
```python
# Without select_related (N+1 problem)
posts = Post.objects.all()
for post in posts:
    print(post.author.username)  # 1 + N queries

# With select_related (1 query)
posts = Post.objects.select_related('author')
for post in posts:
    print(post.author.username)  # Only 1 query total

# Multiple relations
posts = Post.objects.select_related('author', 'category')

# Chained relations
comments = Comment.objects.select_related('post__author')
```

### Prefetch Related (for ManyToMany/Reverse FK)
```python
# Without prefetch_related (N+1 problem)
posts = Post.objects.all()
for post in posts:
    print(post.tags.all())  # 1 + N queries

# With prefetch_related (2 queries)
posts = Post.objects.prefetch_related('tags')
for post in posts:
    print(post.tags.all())  # 1 query for posts + 1 for tags

# Multiple relations
posts = Post.objects.prefetch_related('tags', 'comments')

# Reverse relations
users = User.objects.prefetch_related('blog_posts')

# Custom prefetch
from django.db.models import Prefetch

posts = Post.objects.prefetch_related(
    Prefetch('comments', queryset=Comment.objects.filter(approved=True))
)
```

### Combining Select & Prefetch
```python
# Optimize complex queries
posts = Post.objects.select_related('author').prefetch_related(
    'tags',
    'comments__author'
)
```

---

## Performance Optimization

### Only/Defer (Select Specific Fields)
```python
# Only get specific fields
Post.objects.only('id', 'title')

# Get all except specific fields
Post.objects.defer('content', 'body')

# With related fields
Post.objects.select_related('author').only('title', 'author__username')
```

### Values/Values List (Get Dictionaries/Tuples)
```python
# Get dictionaries
posts = Post.objects.values('id', 'title', 'author__username')
# [{'id': 1, 'title': 'Post 1', 'author__username': 'john'}, ...]

# Get tuples
posts = Post.objects.values_list('id', 'title')
# [(1, 'Post 1'), (2, 'Post 2'), ...]

# Get single field as flat list
post_ids = Post.objects.values_list('id', flat=True)
# [1, 2, 3, 4, 5]

# Named tuples
posts = Post.objects.values_list('id', 'title', named=True)
# [Row(id=1, title='Post 1'), ...]
```

### Iterator (Memory Efficient)
```python
# Process large querysets without loading all into memory
for post in Post.objects.iterator():
    process(post)

# With chunk size
for post in Post.objects.iterator(chunk_size=1000):
    process(post)
```

### Database Functions
```python
from django.db.models.functions import Length, Lower, Upper, Concat, Substr

# String length
Post.objects.filter(title__length__gt=50)
Post.objects.annotate(title_length=Length('title'))

# Case conversion
Post.objects.annotate(title_lower=Lower('title'))

# String concatenation
from django.db.models import Value
Post.objects.annotate(
    full_info=Concat('title', Value(' - '), 'author__username')
)

# Substring
Post.objects.annotate(title_preview=Substr('title', 1, 50))
```

---

## Exists & Count

### Exists
```python
# Check if records exist (efficient)
has_posts = Post.objects.filter(author=user).exists()  # Returns True/False

# More efficient than
has_posts = Post.objects.filter(author=user).count() > 0  # Don't do this
has_posts = bool(Post.objects.filter(author=user))  # Don't do this
```

### Count
```python
# Count records
total = Post.objects.count()
published = Post.objects.filter(status='PB').count()

# Count with distinct
author_count = Post.objects.values('author').distinct().count()

# Count in annotation
User.objects.annotate(post_count=Count('blog_posts'))
```

---

## Date & Time Queries

### Date Lookups
```python
from datetime import datetime, timedelta
from django.utils import timezone

# Exact date
Post.objects.filter(created__date=datetime(2024, 1, 1).date())

# Year, month, day
Post.objects.filter(created__year=2024)
Post.objects.filter(created__month=12)
Post.objects.filter(created__day=25)
Post.objects.filter(created__week=52)
Post.objects.filter(created__week_day=2)  # 1=Sunday, 7=Saturday
Post.objects.filter(created__quarter=4)

# Date comparisons
Post.objects.filter(created__date__gt=datetime(2024, 1, 1).date())
Post.objects.filter(created__date__lte=timezone.now().date())

# Date range
start_date = timezone.now() - timedelta(days=7)
Post.objects.filter(created__gte=start_date)

# Between dates
Post.objects.filter(
    created__date__range=(datetime(2024, 1, 1).date(), datetime(2024, 12, 31).date())
)
```

### Time Lookups
```python
# Time components
Post.objects.filter(created__hour=14)
Post.objects.filter(created__minute=30)
Post.objects.filter(created__second=45)

# Time range
from datetime import time
Post.objects.filter(created__time__range=(time(9, 0), time(17, 0)))
```

### Extract & Trunc
```python
from django.db.models.functions import ExtractYear, ExtractMonth, TruncDate, TruncMonth

# Extract parts
posts = Post.objects.annotate(
    year=ExtractYear('created'),
    month=ExtractMonth('created')
)

# Truncate to date/month/year
posts = Post.objects.annotate(created_date=TruncDate('created'))
posts_by_month = Post.objects.annotate(
    month=TruncMonth('created')
).values('month').annotate(count=Count('id'))
```

---

## Raw SQL & Custom Queries

### Raw SQL
```python
# Execute raw SQL
posts = Post.objects.raw('SELECT * FROM blog_post WHERE status = %s', ['PB'])
for post in posts:
    print(post.title)

# With parameters (always use parameterization!)
posts = Post.objects.raw(
    'SELECT * FROM blog_post WHERE author_id = %s AND status = %s',
    [user.id, 'PB']
)

# Map to different fields
posts = Post.objects.raw(
    'SELECT id, title as post_title FROM blog_post'
)
```

### Direct Database Queries
```python
from django.db import connection

with connection.cursor() as cursor:
    cursor.execute("SELECT * FROM blog_post WHERE status = %s", ['PB'])
    rows = cursor.fetchall()
    
    # Or fetchone() for single row
    cursor.execute("SELECT COUNT(*) FROM blog_post")
    count = cursor.fetchone()[0]
```

### Extra (Less recommended, prefer annotate/filter)
```python
# Add custom SQL to queryset
posts = Post.objects.extra(
    select={'is_recent': "created > '2024-01-01'"},
    where=["status = 'PB'"]
)
```

---

## Transactions

### Atomic Transactions
```python
from django.db import transaction

# Atomic block
with transaction.atomic():
    post = Post.objects.create(title="My Post")
    Comment.objects.create(post=post, text="First comment")
    # If any error occurs, both are rolled back

# Atomic decorator
@transaction.atomic
def create_post_with_comment(title, comment_text):
    post = Post.objects.create(title=title)
    Comment.objects.create(post=post, text=comment_text)
    return post
```

### Savepoints
```python
from django.db import transaction

with transaction.atomic():
    post = Post.objects.create(title="My Post")
    
    # Create savepoint
    sid = transaction.savepoint()
    
    try:
        # Risky operation
        comment = Comment.objects.create(post=post, text="Comment")
    except Exception:
        # Rollback to savepoint
        transaction.savepoint_rollback(sid)
    else:
        # Commit savepoint
        transaction.savepoint_commit(sid)
```

### Transaction Management
```python
# Start transaction manually
transaction.set_autocommit(False)
try:
    # Your operations
    post = Post.objects.create(title="My Post")
    transaction.commit()
except Exception:
    transaction.rollback()
finally:
    transaction.set_autocommit(True)
```

---

## Common Patterns & Best Practices

### Chaining QuerySets
```python
# QuerySets are lazy - they're not executed until evaluated
qs = Post.objects.all()  # No DB hit
qs = qs.filter(status='PB')  # Still no DB hit
qs = qs.order_by('-created')  # Still no DB hit
list(qs)  # NOW it hits the database

# Efficient chaining
def get_published_posts(author=None):
    qs = Post.objects.filter(status='PB')
    if author:
        qs = qs.filter(author=author)
    return qs.select_related('author').order_by('-created')
```

### Avoiding N+1 Queries
```python
# BAD: N+1 queries
posts = Post.objects.all()
for post in posts:
    print(post.author.username)  # N extra queries

# GOOD: Use select_related
posts = Post.objects.select_related('author')
for post in posts:
    print(post.author.username)  # Only 1 query

# BAD: N+1 for ManyToMany
posts = Post.objects.all()
for post in posts:
    print(post.tags.all())  # N extra queries

# GOOD: Use prefetch_related
posts = Post.objects.prefetch_related('tags')
for post in posts:
    print(post.tags.all())  # Only 2 queries
```

### QuerySet Caching
```python
# QuerySet is cached after evaluation
posts = Post.objects.all()
list(posts)  # Evaluates and caches
list(posts)  # Uses cache, no DB hit

# But individual queries aren't cached
Post.objects.get(id=1)  # DB query
Post.objects.get(id=1)  # DB query again (not cached)
```

### Union, Intersection, Difference
```python
# Union (combine querysets)
qs1 = Post.objects.filter(status='PB')
qs2 = Post.objects.filter(created__year=2024)
combined = qs1.union(qs2)

# Intersection (records in both)
common = qs1.intersection(qs2)

# Difference (records in first but not second)
diff = qs1.difference(qs2)
```

### Subqueries
```python
from django.db.models import OuterRef, Subquery

# Get latest comment for each post
latest_comment = Comment.objects.filter(
    post=OuterRef('pk')
).order_by('-created')

posts = Post.objects.annotate(
    latest_comment=Subquery(latest_comment.values('text')[:1])
)
```

### Conditional Expressions
```python
from django.db.models import Case, When, Value, CharField

# Categorize posts
posts = Post.objects.annotate(
    category=Case(
        When(views__lt=100, then=Value('Low')),
        When(views__lt=1000, then=Value('Medium')),
        default=Value('High'),
        output_field=CharField()
    )
)
```

### Custom Managers & QuerySets
```python
# Custom QuerySet
class PostQuerySet(models.QuerySet):
    def published(self):
        return self.filter(status='PB')
    
    def by_author(self, author):
        return self.filter(author=author)

# Custom Manager
class PostManager(models.Manager):
    def get_queryset(self):
        return PostQuerySet(self.model, using=self._db)
    
    def published(self):
        return self.get_queryset().published()

# In model
class Post(models.Model):
    # ... fields ...
    objects = PostManager()

# Usage
Post.objects.published()
Post.objects.published().by_author(user)
```

---

## 🎯 Quick Reference

### Most Common Operations
```python
# CRUD
Post.objects.create(...)           # Create
Post.objects.get(id=1)             # Read one
Post.objects.all()                 # Read all
Post.objects.filter(...).update()  # Update
Post.objects.filter(...).delete()  # Delete

# Filtering
.filter(field=value)               # Equals
.filter(field__icontains='text')   # Contains (case-insensitive)
.filter(field__gt=10)              # Greater than
.filter(field__in=[1,2,3])         # In list
.exclude(field=value)              # Not equals

# Optimization
.select_related('fk_field')        # JOIN for ForeignKey
.prefetch_related('m2m_field')     # Separate query for ManyToMany
.only('field1', 'field2')          # Select specific fields
.values('field1', 'field2')        # Get dicts
.count()                           # Count records
.exists()                          # Check existence

# Ordering
.order_by('field')                 # Ascending
.order_by('-field')                # Descending
```

---

## 💡 Performance Tips

1. **Always use `select_related()` for ForeignKey/OneToOne**
2. **Always use `prefetch_related()` for ManyToMany/Reverse FK**
3. **Use `.exists()` instead of `.count() > 0`**
4. **Use `.iterator()` for large querysets**
5. **Use `bulk_create()` instead of multiple `.create()` calls**
6. **Use `.update()` instead of looping and `.save()`**
7. **Use `.only()` or `.defer()` when you don't need all fields**
8. **Use `.values()` or `.values_list()` when you don't need model instances**
9. **Add database indexes for frequently filtered fields**
10. **Use Django Debug Toolbar to identify slow queries**

---

## 🔍 Debugging QuerySets

```python
# See the SQL query
print(Post.objects.filter(status='PB').query)

# Count queries
from django.db import connection
from django.test.utils import override_settings

with override_settings(DEBUG=True):
    # Your code here
    print(len(connection.queries))
    print(connection.queries)

# Pretty print query
import sqlparse
print(sqlparse.format(str(qs.query), reindent=True))
```

---

**📚 Official Documentation:** https://docs.djangoproject.com/en/stable/ref/models/querysets/

**🎓 This cheatsheet covers Django 4.x/5.x QuerySet API**
