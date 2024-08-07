# 상태관리

태그: 코드 베이스

<aside>
💡 이 템플릿은 zustand, react-query에 대한 컨텍스트 및 지침을 제공합니다.
파일 네이밍규칙 및 작성 위치는 [Code Style Guide](https://www.notion.so/Code-Style-Guide-4d342a870bc84ee4b5816282500893f6?pvs=21) [React Style Guide](https://www.notion.so/React-Style-Guide-47bc247adc214fd3ab0bf408eb0515f9?pvs=21)   페이지를 참고바랍니다.

</aside>

# 1. React-Query

---

- B/E API Server 요청 및 Server side 관리를 위한 라이브러리로 React-query를 사용합니다. (@tanstack/react-query)

[https://github.com/ssi02014/react-query-tutorial](https://github.com/ssi02014/react-query-tutorial)

```tsx
function getSinglePost = ({ queryKey }: { queryKey: [string, string ]}) => {
  const [_1, id] = queryKey;
  
  try {
	  const res = customAxios.get(`/api/posts/${id}`);
	  return res.data;
  } catch (e) {
    e.queryKey = queryKey;
    return Promise.reject(e);
  }
}

export function useGetSinglePost ({ id }: SinglePostRequestType) = {
	return useQuery<IPost, AxiosError, IPost, [_1: string, _2: string]>({
	  queryKey: ['posts', id],
	  queryFn: getSinglePost,
	});
}
```

```tsx
function createEditing(body: EditingRequest) {
	try {
	  const res = customAxios.post('/api/service/editing', body);
	  return res.data;
  } catch (e) {
    e.queryKey = queryKey;
    return Promise.reject(e);
  }
};

export default function useCreateEditing() {
  return useMutation<EditingCreateResponse, Error, EditingRequest>({
    mutationFn: createEditing,
    onMutate: () => {},
    onSuccess: () => {},
    onError: () => {},
  });
}

```

- 파일명은 use로 시작하며 기능명, 데이터 명을 유추 할 수 있게 작성한다.
    
    @/hooks/use[’기능명’].tsx
    
- props에 따른 API call은 queryKey의 의존성 배열에 선언한다.
- useQuery의 경우 API method는 **get**으로 제한한다.
- get 이외의 method는 useMutation을 사용한다
- queryKey, queryFn 외의 option은 default 값을 유지하되, 필요에 따라 추가한다.
- useQuery 타입은
<반환하는 데이터 타입, AxiosError, Mutate 함수에 전달되는 변수의 타입, queryKey 타입> 순으로 정의 된다.

# 2. Zustand

---

- Client side 상태관리를 위한 라이브러리로 Zustand를 코딩사용합니다.

[Zustand Documentation](https://docs.pmnd.rs/zustand/getting-started/introduction)

```tsx
interface EditingStoreType {
  id: number;
  color: string;
  setId: (id: number) => void;
  setColor: (color: string) => void;
}

const initialState = {
  id: 0,
  color: '#000000',
};

export default const useEditingStore = create<EditingStore>((get, set) => ({
	...initialState,
  setId: (id: number) => {
    set({
      id,
    });
  },
  setColor: (color: string) => {
	  set((state) => ({
		  ...state,
	    color,
	  }));
  },
}));
```

- 파일명은 use로 시작하며 기능명, 데이터 명을 유추 할 수 있게 작성한다.
    
    @/store/use[’기능명’]Store.tsx
    
- store의 props 타입은 각 store안에서 정의한다.