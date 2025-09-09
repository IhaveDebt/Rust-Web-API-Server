use axum::{
    extract::{Path, State},
    routing::{get, post, delete},
    Json, Router,
};
use serde::{Deserialize, Serialize};
use std::{
    collections::HashMap,
    net::SocketAddr,
    sync::{Arc, Mutex},
};
use uuid::Uuid;

#[derive(Debug, Clone, Serialize, Deserialize)]
struct User {
    id: String,
    name: String,
    email: String,
}

type Db = Arc<Mutex<HashMap<String, User>>>;

#[tokio::main]
async fn main() {
    let db: Db = Arc::new(Mutex::new(HashMap::new()));

    let app = Router::new()
        .route("/", get(root))
        .route("/users", get(list_users).post(create_user))
        .route("/users/:id", get(get_user).delete(delete_user))
        .with_state(db.clone());

    let addr = SocketAddr::from(([127, 0, 0, 1], 3000));
    println!("🚀 Server running at http://{}", addr);
    axum::Server::bind(&addr)
        .serve(app.into_make_service())
        .await
        .unwrap();
}

// ---------------- Handlers ----------------

async fn root() -> &'static str {
    "📡 Welcome to the Rust REST API!"
}

async fn list_users(State(db): State<Db>) -> Json<Vec<User>> {
    let db = db.lock().unwrap();
    Json(db.values().cloned().collect())
}

async fn get_user(Path(id): Path<String>, State(db): State<Db>) -> Json<Option<User>> {
    let db = db.lock().unwrap();
    Json(db.get(&id).cloned())
}

#[derive(Debug, Deserialize)]
struct CreateUser {
    name: String,
    email: String,
}

async fn create_user(State(db): State<Db>, Json(payload): Json<CreateUser>) -> Json<User> {
    let id = Uuid::new_v4().to_string();
    let user = User {
        id: id.clone(),
        name: payload.name,
        email: payload.email,
    };

    db.lock().unwrap().insert(id.clone(), user.clone());
    Json(user)
}

async fn delete_user(Path(id): Path<String>, State(db): State<Db>) -> &'static str {
    let mut db = db.lock().unwrap();
    if db.remove(&id).is_some() {
        "🗑️ User deleted"
    } else {
        "❌ User not found"
    }
}
