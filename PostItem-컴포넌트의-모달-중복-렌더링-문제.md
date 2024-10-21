## 문제 상황

여러 개의 `PostItem` 컴포넌트가 반복 렌더링되면서 각 `PostItem`에 모달이 중복으로 렌더링되는 문제가 발생하였습니다.  
이로 인해 모달이 겹쳐서 배경이 새까맣게 변하는 오류가 있었습니다.

## 원인 추론

`PostItem` 컴포넌트가 각 게시글에 대해 독립적으로 모달을 렌더링하도록 구현되어 있어, 여러 개의 모달이 동시에 열릴 수 있는 구조였습니다.

## 해결 방안

1. **상태 추가**: `Feed` 컴포넌트에 `selectedPost`라는 상태를 추가하여 현재 모달이 열려 있는 게시글의 ID를 추적했습니다.
2. **모달 열기**: `setSelectedPost(post.id)`를 통해 특정 게시글에만 모달이 열리도록 설정했습니다.
3. **조건부 렌더링**: `PostItem` 컴포넌트에서 `useLocation` 훅을 사용하여 현재 페이지 경로를 추적했습니다.
4. **모달이 렌더링될 조건 추가**: 현재 경로가 detail 페이지이거나, `selectedPost` 상태가 현재 게시글의 ID와 일치할 때만 모달이 렌더링되도록 했습니다.

## 코드

### PostFeed.jsx

```javascript
import { useInfiniteQuery } from "@tanstack/react-query"; 
import useAPI from "../../hooks/useAPI";
import React, { useState } from "react";

const LIMIT = 10; // 한 번에 불러올 게시물 수

export default function Feed() {
  const { get, post } = useAPI();
  const [selectedPost, setSelectedPost] = useState(null);

  return (
    <ul>
      {page.posts.map((post) => (
        <li key={post.id}>
          <PostItem
            post={post}
            selectedPost={selectedPost}
            setSelectedPost={() => setSelectedPost(post.id)}
          />
        </li>
      ))}
    </ul>
  );
}
```

### PostItem.jsx
```javascript
import React, { useEffect, useState } from "react";
import { Link, useLocation } from "react-router-dom";
import useAPI from "../../hooks/useAPI";
import { useDispatch } from "react-redux";

const formatDate = (dateString) => {
  const date = new Date(dateString);
  const year = date.getFullYear();
  const month = date.getMonth() + 1;
  const day = date.getDate();
  return `${year}년 ${month}월 ${day}일`;
};

const PostItem = ({ post, selectedPost, setSelectedPost }) => {
  const location = useLocation();
  const path = location.pathname;

  const { del } = useAPI();
  const imageArray = post.image ? post.image.split(",") : [];
  const dispatch = useDispatch();

  const handleOpenOptionsModal = () => {
    if (!path.includes("detail")) {
      setSelectedPost();
    }
    const options = [
      { text: "삭제", actionId: "optionDelete" },
      { text: "수정", actionId: "optionEdit" },
    ];
  };

  return (
    <div>
      {/* 다른 PostItem 내용 */}
      {(path.includes("detail") || selectedPost === post.id) && (
        <>
          <OptionsModal actionHandlers={actionHandlersOptions} />
          <ConfirmModal actionHandlers={actionHandlersConfirm} />
        </>
      )}
    </div>
  );
};



