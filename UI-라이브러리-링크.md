- UI 라이브러리
    
    ### 1. 컴포넌트 라이브러리
    
    **선택지: Radix UI, Shadcn, MUI, Chakra-UI**
    
    1. Emotion 기반의 UI 라이브러리를 선택 → shadcn, radix ui 탈락
    2. MUI vs Chakra-UI
        
        서비스를 제작하면서 중요하게 생각하는 점은, shadcn 처럼 자유롭게 스타일을 수정 및 변경할 수 있는지 여부였다.
        
        몇몇 컴포넌트 (모달, 토스트) 등은 직접 제작할 수 있지만, 달력과 같은 복잡한 컴포넌트는 직접 사용하기보다 제공되는 컴포넌트를 사용하는게 편리하다.
        
        “쉬운 커스터마이징”의 관점에서 Chakra-UI + Emotion은 좋은 선택이다.
        
        다음과 같이 커스터마이징이 가능하다.
        
        ```tsx
        // theme/components/Button.ts
        export const Button = {
          baseStyle: {
            fontWeight: 'bold',
            borderRadius: 'md',
          },
          variants: {
            solid: {
              bg: 'green.400',
              color: 'white',
            },
          },
        }
        
        // theme/index.ts
        export const theme = extendTheme({
          components: { Button },
        })
        ```
        
        반면, MUI에서는 아래와 같이 커스터마이징을 하는데, 이는 구조가 깊고 클래스명도 난해하며 복잡한 커스터마이징에는 불편하거나 비효율적이다.
        
        ```tsx
        const theme = createTheme({
          components: {
            MuiButton: {
              styleOverrides: {
                root: {
                  borderRadius: 8,
                },
              },
            },
          },
        })
        ```
        
    
    ### 2.  아이콘 라이브러리
    
    **LucideIcon**
    
    어떤 라이브러리르 사용하던, Chakra-UI의 Icon 컴포넌트에 as 속성을 통해 아이콘을 할당할 수 있어, 편리하게 개발이 가능하다.
    
    사용 경험이 많고, 피그마 플러그인을 제공하며, 이쁜 디자인을 가진 Lucide Icon을 사용한다.
    
    ```tsx
    import { Icon } from '@chakra-ui/react'
    import { Heart } from 'lucide-react'
    
    <Icon as={Heart} boxSize={6} color="red.400" />
    ```