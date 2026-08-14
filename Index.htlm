<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>API Integration Project - Helix Academy</title>
    <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <style>
        /* ============================================
           COMPLETE STYLES - Everything included
           ============================================ */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: #f0f2f5;
            color: #333;
        }

        #root {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
        }

        .app-header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 20px;
            text-align: center;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        .app-header h1 {
            font-size: 2rem;
            margin-bottom: 5px;
        }

        .app-header p {
            opacity: 0.9;
            font-size: 1rem;
        }

        .container {
            display: flex;
            flex: 1;
            gap: 20px;
            padding: 20px;
            max-width: 1400px;
            margin: 0 auto;
            width: 100%;
        }

        .sidebar {
            width: 280px;
            flex-shrink: 0;
            display: flex;
            flex-direction: column;
            gap: 20px;
        }

        .main-content {
            flex: 1;
            background: white;
            border-radius: 12px;
            padding: 20px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.05);
        }

        .api-status {
            background: white;
            padding: 15px;
            border-radius: 12px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.05);
        }

        .api-status h3 {
            margin-bottom: 10px;
            color: #667eea;
        }

        .api-status p {
            margin: 5px 0;
            font-size: 14px;
        }

        .api-status .status-connected {
            color: #28a745;
        }

        .api-status .status-loading {
            color: #ffc107;
        }

        .api-status .status-error {
            color: #dc3545;
        }

        .navigation {
            display: flex;
            flex-direction: column;
            gap: 8px;
            background: white;
            padding: 15px;
            border-radius: 12px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.05);
        }

        .nav-btn {
            padding: 12px 16px;
            border: none;
            border-radius: 8px;
            background: transparent;
            cursor: pointer;
            font-size: 16px;
            text-align: left;
            transition: all 0.3s ease;
            font-weight: 500;
        }

        .nav-btn:hover {
            background: #f0f2f5;
        }

        .nav-btn.active {
            background: #667eea;
            color: white;
        }

        .section {
            animation: fadeIn 0.3s ease;
        }

        .section h2 {
            color: #333;
            margin-bottom: 20px;
            padding-bottom: 10px;
            border-bottom: 2px solid #f0f2f5;
        }

        .card {
            background: white;
            border-radius: 10px;
            padding: 16px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.06);
            border: 1px solid #f0f2f5;
            transition: transform 0.2s ease, box-shadow 0.2s ease;
        }

        .card:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 16px rgba(0,0,0,0.1);
        }

        .user-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 16px;
        }

        .user-card h3 {
            color: #667eea;
            margin-bottom: 8px;
        }

        .user-card p {
            font-size: 14px;
            color: #666;
            margin: 4px 0;
        }

        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
            gap: 16px;
        }

        .product-card .price {
            font-size: 20px;
            font-weight: bold;
            color: #28a745;
            margin: 8px 0;
        }

        .product-card .market {
            color: #6c757d;
            font-size: 14px;
        }

        .product-card .description {
            color: #666;
            font-size: 13px;
            margin-top: 8px;
        }

        .post-list {
            display: flex;
            flex-direction: column;
            gap: 16px;
        }

        .post-card h3 {
            color: #333;
            margin-bottom: 8px;
        }

        .post-card p {
            color: #666;
            line-height: 1.6;
        }

        .post-actions {
            display: flex;
            gap: 10px;
            margin-top: 12px;
            flex-wrap: wrap;
        }

        .comment-list {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .comment-card h4 {
            color: #667eea;
            margin-bottom: 4px;
        }

        .comment-card .email {
            color: #6c757d;
            font-size: 13px;
            margin-bottom: 8px;
        }

        .comment-card p {
            color: #666;
            line-height: 1.5;
        }

        .form {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 10px;
            margin-bottom: 24px;
            border: 1px solid #e9ecef;
        }

        .form h3 {
            margin-bottom: 12px;
            color: #333;
        }

        .input {
            width: 100%;
            padding: 10px 14px;
            border: 1px solid #ddd;
            border-radius: 8px;
            font-size: 14px;
            margin-bottom: 10px;
            transition: border-color 0.3s ease;
        }

        .input:focus {
            outline: none;
            border-color: #667eea;
        }

        .textarea {
            min-height: 80px;
            resize: vertical;
        }

        .btn {
            padding: 10px 20px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-size: 14px;
            font-weight: 500;
            transition: all 0.3s ease;
        }

        .btn:hover {
            transform: translateY(-1px);
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
        }

        .btn-primary {
            background: #667eea;
            color: white;
        }

        .btn-success {
            background: #28a745;
            color: white;
        }

        .btn-warning {
            background: #ffc107;
            color: #333;
        }

        .btn-danger {
            background: #dc3545;
            color: white;
        }

        .btn-secondary {
            background: #6c757d;
            color: white;
        }

        .loading {
            text-align: center;
            padding: 40px;
            color: #667eea;
            font-size: 18px;
        }

        .error {
            background: #f8d7da;
            color: #721c24;
            padding: 15px;
            border-radius: 8px;
            border: 1px solid #f5c6cb;
        }

        .app-footer {
            background: #f8f9fa;
            text-align: center;
            padding: 16px;
            color: #6c757d;
            border-top: 1px solid #e9ecef;
            margin-top: 20px;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .container {
                flex-direction: column;
                padding: 10px;
            }

            .sidebar {
                width: 100%;
                flex-direction: row;
                flex-wrap: wrap;
            }

            .navigation {
                flex-direction: row;
                flex-wrap: wrap;
                justify-content: center;
            }

            .nav-btn {
                flex: 1;
                min-width: 100px;
                text-align: center;
                font-size: 14px;
            }

            .user-grid,
            .product-grid {
                grid-template-columns: 1fr;
            }

            .app-header h1 {
                font-size: 1.5rem;
            }
        }
    </style>
</head>
<body>
    <div id="root"></div>

    <script type="text/babel">
        // ============================================
        // COMPLETE REACT APPLICATION
        // All code in one file - Ready for GitHub
        // ============================================

        const { useState, useEffect, createContext, useContext } = React;

        // ============================================
        // 1. API CONTEXT
        // ============================================
        const APIContext = createContext();

        const APIProvider = ({ children }) => {
            const [users, setUsers] = useState([]);
            const [posts, setPosts] = useState([]);
            const [products, setProducts] = useState([]);
            const [comments, setComments] = useState([]);
            const [loading, setLoading] = useState(false);
            const [error, setError] = useState(null);

            const API_BASE_URL = 'https://jsonplaceholder.typicode.com';

            // GET Users
            const fetchUsers = async () => {
                setLoading(true);
                setError(null);
                try {
                    const response = await fetch(`${API_BASE_URL}/users`);
                    if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
                    const data = await response.json();
                    setUsers(data);
                } catch (err) {
                    setError(err.message);
                    console.error('Error fetching users:', err);
                } finally {
                    setLoading(false);
                }
            };

            // GET Posts
            const fetchPosts = async () => {
                setLoading(true);
                setError(null);
                try {
                    const response = await fetch(`${API_BASE_URL}/posts`);
                    if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
                    const data = await response.json();
                    setPosts(data.slice(0, 10));
                } catch (err) {
                    setError(err.message);
                    console.error('Error fetching posts:', err);
                } finally {
                    setLoading(false);
                }
            };

            // GET Products
            const fetchProducts = async () => {
                setLoading(true);
                setError(null);
                try {
                    const response = await fetch(`${API_BASE_URL}/posts`);
                    if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
                    const data = await response.json();
                    const productsData = data.slice(0, 8).map((item, index) => ({
                        id: item.id,
                        name: item.title.split(' ').slice(0, 3).join(' '),
                        price: Math.floor(Math.random() * 500) + 50,
                        market: ['Addis Ababa', 'Adama', 'Bahir Dar', 'Hawassa'][index % 4],
                        description: item.body,
                    }));
                    setProducts(productsData);
                } catch (err) {
                    setError(err.message);
                    console.error('Error fetching products:', err);
                } finally {
                    setLoading(false);
                }
            };

            // GET Comments
            const fetchComments = async () => {
                setLoading(true);
                setError(null);
                try {
                    const response = await fetch(`${API_BASE_URL}/comments`);
                    if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
                    const data = await response.json();
                    setComments(data.slice(0, 6));
                } catch (err) {
                    setError(err.message);
                    console.error('Error fetching comments:', err);
                } finally {
                    setLoading(false);
                }
            };

            // CREATE Post
            const createPost = async (newPost) => {
                setLoading(true);
                setError(null);
                try {
                    const response = await fetch(`${API_BASE_URL}/posts`, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(newPost),
                    });
                    if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
                    const data = await response.json();
                    setPosts(prev => [data, ...prev]);
                    return data;
                } catch (err) {
                    setError(err.message);
                    console.error('Error creating post:', err);
                } finally {
                    setLoading(false);
                }
            };

            // UPDATE Post
            const updatePost = async (id, updatedData) => {
                setLoading(true);
                setError(null);
                try {
                    const response = await fetch(`${API_BASE_URL}/posts/${id}`, {
                        method: 'PUT',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(updatedData),
                    });
                    if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
                    const data = await response.json();
                    setPosts(prev => prev.map(post =>
                        post.id === id ? { ...post, ...data } : post
                    ));
                    return data;
                } catch (err) {
                    setError(err.message);
                    console.error('Error updating post:', err);
                } finally {
                    setLoading(false);
                }
            };

            // DELETE Post
            const deletePost = async (id) => {
                setLoading(true);
                setError(null);
                try {
                    const response = await fetch(`${API_BASE_URL}/posts/${id}`, {
                        method: 'DELETE',
                    });
                    if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
                    setPosts(prev => prev.filter(post => post.id !== id));
                    return true;
                } catch (err) {
                    setError(err.message);
                    console.error('Error deleting post:', err);
                } finally {
                    setLoading(false);
                }
            };

            // Load all data on mount
            useEffect(() => {
                const loadAllData = async () => {
                    await Promise.all([
                        fetchUsers(),
                        fetchPosts(),
                        fetchProducts(),
                        fetchComments(),
                    ]);
                };
                loadAllData();
            }, []);

            const contextValue = {
                users,
                posts,
                products,
                comments,
                loading,
                error,
                fetchUsers,
                fetchPosts,
                fetchProducts,
                fetchComments,
                createPost,
                updatePost,
                deletePost,
                API_BASE_URL,
            };

            return React.createElement(
                APIContext.Provider,
                { value: contextValue },
                children
            );
        };

        // Custom Hook
        const useAPI = () => {
            const context = useContext(APIContext);
            if (!context) {
                throw new Error('useAPI must be used within an APIProvider');
            }
            return context;
        };

        // ============================================
        // 2. COMPONENTS
        // ============================================

        // UserList Component
        const UserList = () => {
            const { users, loading, error } = useAPI();

            if (loading) return React.createElement('div', { className: 'loading' }, 'Loading users...');
            if (error) return React.createElement('div', { className: 'error' }, `Error: ${error}`);

            return React.createElement(
                'div',
                { className: 'section' },
                React.createElement('h2', null, '👤 Users List'),
                React.createElement(
                    'div',
                    { className: 'user-grid' },
                    users.map(user =>
                        React.createElement(
                            'div',
                            { key: user.id, className: 'card user-card' },
                            React.createElement('h3', null, user.name),
                            React.createElement('p', null, `📧 ${user.email}`),
                            React.createElement('p', null, `📱 ${user.phone}`),
                            React.createElement('p', null, `🏢 ${user.company?.name}`)
                        )
                    )
                )
            );
        };

        // PostList Component with CRUD
        const PostList = () => {
            const { posts, loading, error, createPost, updatePost, deletePost } = useAPI();
            const [newPostTitle, setNewPostTitle] = useState('');
            const [newPostBody, setNewPostBody] = useState('');
            const [editingId, setEditingId] = useState(null);
            const [editTitle, setEditTitle] = useState('');
            const [editBody, setEditBody] = useState('');

            const handleCreatePost = async (e) => {
                e.preventDefault();
                if (!newPostTitle.trim() || !newPostBody.trim()) return;
                await createPost({ title: newPostTitle, body: newPostBody, userId: 1 });
                setNewPostTitle('');
                setNewPostBody('');
            };

            const handleUpdatePost = async (e) => {
                e.preventDefault();
                if (!editTitle.trim() || !editBody.trim()) return;
                await updatePost(editingId, { title: editTitle, body: editBody });
                setEditingId(null);
                setEditTitle('');
                setEditBody('');
            };

            const handleDeletePost = async (id) => {
                if (window.confirm('Are you sure you want to delete this post?')) {
                    await deletePost(id);
                }
            };

            const startEditing = (post) => {
                setEditingId(post.id);
                setEditTitle(post.title);
                setEditBody(post.body);
            };

            if (loading) return React.createElement('div', { className: 'loading' }, 'Loading posts...');
            if (error) return React.createElement('div', { className: 'error' }, `Error: ${error}`);

            return React.createElement(
                'div',
                { className: 'section' },
                React.createElement('h2', null, '📝 Posts Management'),

                // Create Post Form
                React.createElement(
                    'form',
                    { onSubmit: handleCreatePost, className: 'form' },
                    React.createElement('h3', null, 'Create New Post'),
                    React.createElement('input', {
                        type: 'text',
                        placeholder: 'Post Title',
                        value: newPostTitle,
                        onChange: (e) => setNewPostTitle(e.target.value),
                        className: 'input'
                    }),
                    React.createElement('textarea', {
                        placeholder: 'Post Body',
                        value: newPostBody,
                        onChange: (e) => setNewPostBody(e.target.value),
                        className: 'input textarea'
                    }),
                    React.createElement(
                        'button',
                        { type: 'submit', className: 'btn btn-primary' },
                        '➕ Create Post'
                    )
                ),

                // Update Post Form
                editingId && React.createElement(
                    'form',
                    { onSubmit: handleUpdatePost, className: 'form' },
                    React.createElement('h3', null, '✏️ Edit Post'),
                    React.createElement('input', {
                        type: 'text',
                        placeholder: 'Edit Title',
                        value: editTitle,
                        onChange: (e) => setEditTitle(e.target.value),
                        className: 'input'
                    }),
                    React.createElement('textarea', {
                        placeholder: 'Edit Body',
                        value: editBody,
                        onChange: (e) => setEditBody(e.target.value),
                        className: 'input textarea'
                    }),
                    React.createElement(
                        'button',
                        { type: 'submit', className: 'btn btn-success' },
                        '💾 Update Post'
                    ),
                    React.createElement(
                        'button',
                        {
                            type: 'button',
                            onClick: () => setEditingId(null),
                            className: 'btn btn-secondary'
                        },
                        '❌ Cancel'
                    )
                ),

                // Display Posts
                React.createElement(
                    'div',
                    { className: 'post-list' },
                    posts.map(post =>
                        React.createElement(
                            'div',
                            { key: post.id, className: 'card post-card' },
                            React.createElement('h3', null, post.title),
                            React.createElement('p', null, post.body),
                            React.createElement(
                                'div',
                                { className: 'post-actions' },
                                React.createElement(
                                    'button',
                                    {
                                        onClick: () => startEditing(post),
                                        className: 'btn btn-warning'
                                    },
                                    '✏️ Edit'
                                ),
                                React.createElement(
                                    'button',
                                    {
                                        onClick: () => handleDeletePost(post.id),
                                        className: 'btn btn-danger'
                                    },
                                    '🗑️ Delete'
                                )
                            )
                        )
                    )
                )
            );
        };

        // ProductList Component
        const ProductList = () => {
            const { products, loading, error } = useAPI();

            if (loading) return React.createElement('div', { className: 'loading' }, 'Loading products...');
            if (error) return React.createElement('div', { className: 'error' }, `Error: ${error}`);

            return React.createElement(
                'div',
                { className: 'section' },
                React.createElement('h2', null, '🛒 Products'),
                React.createElement(
                    'div',
                    { className: 'product-grid' },
                    products.map(product =>
                        React.createElement(
                            'div',
                            { key: product.id, className: 'card product-card' },
                            React.createElement('h3', null, product.name),
                            React.createElement('p', { className: 'price' }, `💰 $${product.price}`),
                            React.createElement('p', { className: 'market' }, `📍 ${product.market}`),
                            React.createElement('p', { className: 'description' }, product.description)
                        )
                    )
                )
            );
        };

        // CommentList Component
        const CommentList = () => {
            const { comments, loading, error } = useAPI();

            if (loading) return React.createElement('div', { className: 'loading' }, 'Loading comments...');
            if (error) return React.createElement('div', { className: 'error' }, `Error: ${error}`);

            return React.createElement(
                'div',
                { className: 'section' },
                React.createElement('h2', null, '💬 Comments'),
                React.createElement(
                    'div',
                    { className: 'comment-list' },
                    comments.map(comment =>
                        React.createElement(
                            'div',
                            { key: comment.id, className: 'card comment-card' },
                            React.createElement('h4', null, comment.name),
                            React.createElement('p', { className: 'email' }, `📧 ${comment.email}`),
                            React.createElement('p', null, comment.body)
                        )
                    )
                )
            );
        };

        // APIStatus Component
        const APIStatus = () => {
            const { API_BASE_URL, loading, error } = useAPI();

            const statusClass = error ? 'status-error' : loading ? 'status-loading' : 'status-connected';
            const statusText = error ? '❌ Error' : loading ? '🔄 Loading...' : '✅ Connected';

            return React.createElement(
                'div',
                { className: 'api-status' },
                React.createElement('h3', null, '📡 API Status'),
                React.createElement('p', null, React.createElement('strong', null, 'Endpoint: '), API_BASE_URL),
                React.createElement('p', { className: statusClass },
                    React.createElement('strong', null, 'Status: '), statusText
                ),
                error && React.createElement('p', { className: 'error' },
                    React.createElement('strong', null, 'Error: '), error
                )
            );
        };

        // Navigation Component
        const Navigation = ({ activeSection, setActiveSection }) => {
            const sections = [
                { id: 'users', label: '👤 Users' },
                { id: 'posts', label: '📝 Posts' },
                { id: 'products', label: '🛒 Products' },
                { id: 'comments', label: '💬 Comments' },
            ];

            return React.createElement(
                'nav',
                { className: 'navigation' },
                sections.map(section =>
                    React.createElement(
                        'button',
                        {
                            key: section.id,
                            className: `nav-btn ${activeSection === section.id ? 'active' : ''}`,
                            onClick: () => setActiveSection(section.id)
                        },
                        section.label
                    )
                )
            );
        };

        // ============================================
        // 3. MAIN APP
        // ============================================
        const App = () => {
            const [activeSection, setActiveSection] = useState('users');

            const sections = {
                users: UserList,
                posts: PostList,
                products: ProductList,
                comments: CommentList,
            };

            const ActiveComponent = sections[activeSection];

            return React.createElement(
                APIProvider,
                null,
                React.createElement(
                    'div',
                    { className: 'app' },
                    React.createElement(
                        'header',
                        { className: 'app-header' },
                        React.createElement('h1', null, '🚀 API Integration Project'),
                        React.createElement('p', null, 'Helix Academy - Day 10')
                    ),
                    React.createElement(
                        'div',
                        { className: 'container' },
                        React.createElement(
                            'aside',
                            { className: 'sidebar' },
                            React.createElement(APIStatus, null),
                            React.createElement(Navigation, {
                                activeSection: activeSection,
                                setActiveSection: setActiveSection
                            })
                        ),
                        React.createElement(
                            'main',
                            { className: 'main-content' },
                            React.createElement(
                                'div',
                                { className: 'content-wrapper' },
                                React.createElement(ActiveComponent, null)
                            )
                        )
                    ),
                    React.createElement(
                        'footer',
                        { className: 'app-footer' },
                        React.createElement('p', null, '© 2026 API Integration Demo | Built with React')
                    )
                )
            );
        };

        // ============================================
        // 4. RENDER
        // ============================================
        const root = ReactDOM.createRoot(document.getElementById('root'));
        root.render(React.createElement(App, null));
    </script>
</body>
</html>
