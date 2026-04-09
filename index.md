<div class="hero">
    <h1>Michael's Blog</h1>
    <p>Stories, projects, and thoughts</p>
</div>

<div class="posts-grid">
    {% for post in site.posts %}
    <a href="{{ post.url }}">
        <div class="post-card">
            <h2>{{ post.title }}</h2>
            <p>{{ post.excerpt }}</p>
        </div>
    </a>
    {% endfor %}
</div>