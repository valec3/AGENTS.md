# Zustand Store Template

export const useStore = create(set => ({
  state: '',
  setState: (v) => set({ state: v }),
}))
